# Audit Report — Charges on the bill (Phase 2c, round 1)

Audited folder: `hotel-reservation/` (commit `2eb104f`) and `frontend/` (uncommitted changes on `feature/32-bill`)
Date: 2026-12-29
Files reviewed: 49 changed production files (36 backend, 13 frontend), the payment, refund, outbox and security code they call, and the V1 and V3 triggers. The booking panel and the message files were read as diffs only. Nothing was run: the finding is confirmed by reading the code.

## Summary

| Severity | Count |
| --- | --- |
| Critical | 0 |
| High | 0 |
| Medium | 1 |
| Low | 0 |
| **Total** | 1 |

Issues in `.loop/findings.md` (T-1, T-2, R-1) are not repeated.

## Critical

None found

## High

None found

## Medium

### M-1 — A void after check-out can use up the payment that a failed refund still needs

- **Category:** Functionality (money)
- **Location:**
  - `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/CheckOutService.java` lines 129-136
  - `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/payments/PaymentService.java` lines 536-575 (choice of payment) and 364-376 (`recordable`)
- **Status:** Confirmed by reading the code, not run
- **Problem:** `afterVoid` works out the right amount, but `refundAbove` takes it from the newest payment first. It ignores that a failed card refund of that payment is still open. `recordable` and the `check_refund` trigger both need `returned + failed amount <= payment amount`. Once the void has taken that room, the failed refund can never be recorded or sent again. This breaks "a card refund that failed before stays a case of its own" (Spec 09).

  Inputs that go wrong:
  1. The guest pays the room online: P1 = 800.00.
  2. A charge of 200.00 is added, and the guest pays it by card on `/manage`: P2 = 200.00, the newest payment.
  3. The guest leaves a night early. The room is now 600.00, the bill 800.00 and the money held 1,000.00. Check-out refunds 200.00, all from P2 (R1). The bank rejects it, so R1 is `FAILED`.
  4. A Supervisor voids the charge. The bill is 600.00 and `back = min(1000 - 600, 200) = 200`. `refundAbove(keep = 800)` takes it from P2 again (R2).
  5. For R1, `200 + 200 > 200`, so `canRecord` and `canRepeat` are both false for good.

  Result: the hotel owes the guest another 200.00. P1 still holds it, but no action in the app can return or record it, and `/manage` keeps saying that a refund failed.

  Two variants have the same cause:
  - R2 goes to the card that just rejected R1. If R2 fails too, only one of the two can be recorded.
  - If R1 failed as `charge_already_refunded`, Stripe has no money left on P2 and refuses R2 as well, although P1 could pay it.

  The test `ac5_aVoidAfterCheckOutReturnsOnlyWhatItFrees` has one large payment, so it does not show this.

  Medium and not High: it needs two payments, a failed card refund and a void after check-out on the same booking. The debt to the guest stays visible to staff and guest.
- **How to fix it:**
  1. Add a method to `PaymentService` that refunds a given amount and takes money reserved for an open failed refund last.
  2. Call it from `CheckOutService.afterVoid` in place of `refundAbove`. Leave `refundAbove` as it is for check-out and closing: they return everything above the bill.
  3. Add a test with the five steps above. Expect R2 on P1, and R1 still with `canRecord: true`.
  4. Spec 09, build step 1, names `refundAbove` with keep = held - amount for this. The amount stays the same and only the choice of payment changes, so the owner should adjust that sentence.
- **Solution:**

  Before (`CheckOutService.afterVoid`):
  ```java
  // Keep all but what goes back, not the bill: that would return older money too.
  PaymentService.Held refunded = payments.refundAbove(id, reservation.getBranchId(), held - back,
          RefundReason.BOOKING_MODIFIED);
  ```
  After:
  ```java
  // Only what goes back, not all above the bill: that would return older money too.
  PaymentService.Held refunded = payments.refundFreed(id, reservation.getBranchId(), back,
          RefundReason.BOOKING_MODIFIED);
  ```
  New in `PaymentService`, beside `refundAbove` (every import it needs is already there):
  ```java
  /**
   * Refunds of this amount, newest payment first. What a failed refund still has to return is taken last, or that
   * refund could never be recorded or sent again.
   */
  @Transactional(propagation = Propagation.MANDATORY)
  public Held refundFreed(UUID reservationId, UUID branchId, long amountMinor, RefundReason reason) {
      List<Payment> rows = payments.findByReservationIdIn(List.of(reservationId));
      Map<UUID, Long> failed = rows.stream().filter(row -> recordable(row, rows))
              .collect(groupingBy(Payment::getRefundedPaymentId, summingLong(Payment::getAmountMinor)));
      Map<Payment, Long> held = heldOfEach(rows);
      Map<Payment, Long> given = new LinkedHashMap<>();
      long left = amountMinor;
      for (boolean sparing : List.of(true, false)) {
          for (Map.Entry<Payment, Long> one : held.entrySet()) {
              long spared = sparing ? failed.getOrDefault(one.getKey().getId(), 0L) : 0;
              long amount = Math.min(one.getValue() - spared - given.getOrDefault(one.getKey(), 0L), left);
              if (amount > 0) {
                  given.merge(one.getKey(), amount, Long::sum);
                  left -= amount;
              }
          }
      }
      given.forEach((payment, amount) -> refund(payment, amount, branchId, reason));
      return Held.of(given);
  }
  ```

## Low

None found

## Top Priorities

1. M-1 — money owed to a guest can become impossible to return or record in the app. Fix it before the five parts of Spec 09 are released together.

## Checked and found sound

- **Bill and balance:** staff rows and details, `/manage`, online payment, desk payment, check-out, `settleRefund` and a late card payment all use the bill and the money held. The payment status uses the bill with net paid. `/history` shows the bill. The lists read charges once per page.
- **Locks and two requests at once:** add, void, check-out, undo and payments all lock the reservation first and check again under the lock. `open-in-view` is off, so no old row is reused. An online payment is compared with the balance again under the lock before it is saved. A charge added while the check-out dialog is open changes the compared amounts and gives 409.
- **Idempotency key:** the repeat check runs under the lock and before the stage check. All four values are compared. A voided charge or another booking gives `IDEMPOTENCY_KEY_REUSED`, and the unique index covers two bookings at once.
- **Void after check-out:** the amount is right with a debt, a waiting refund, a failed refund and a second void. The debt is settled only when nothing is owed. Only the choice of payment is wrong (M-1).
- **Taxes and limits:** only active `EXTRAS` or `ALL` percentage rules of the branch's date apply. Inclusive tax is never added to the bill. The limit check divides, so a very large price cannot overflow.
- **Access:** role and branch are checked in the service. Voiding needs Supervisor. Another branch, or a charge of another booking, gets 404.
- **What guests see:** only counting charges, with no ids, employee names or void reasons. The email and the pages escape the description.
- **Logs and audit:** request `toString` methods leave out typed text. Audit rows hold type, amounts and the void reason, never the description.
- **V6:** existing charges get an empty tax list and no key, and adding the columns does not fire the update trigger. That trigger compares whole rows, so the new columns cannot be edited later. The new notification list keeps every old type.
- **Stripe `amount_too_small`:** mapped for the balance payment only and outside the circuit breaker. The page shows no retry button.
- **Browser keys:** the same content keeps its key after a lost answer or a closed dialog. A reused key is dropped, and only the next press takes a new one. One press sends one request.

Accepted by AC-4, so not a finding: after a lost answer to a charge that was in fact saved, a second, truly identical charge is taken as the repeat until the page is reloaded. The dialog warns about it.

## Not checked

- No tests, builds or servers were run, and Stripe's real answer to a very small PHP amount was not tried.
- The three new frontend spec files were not judged.
- Spec 09, build step 1, asks to add `tax_lines` to the `jsonb` columns in `context/architecture.md`. That file does not mention `jsonb` yet, so this documentation step is still open.

## After the audit (2026-12-29)

M-1 is fixed in gtnmnty/Esplenin_backend#81 with `PaymentService.refundSparingFailed`. A second audit of the fix found no new problem in the code. It was also tried with a real Stripe test refund that fails: the void took the money from the other payment, and the failed refund could still be recorded. The sentence in Spec 09, build step 1, is adjusted.
