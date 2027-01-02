# 14 · Disputes and debts (Phase 3c)

**Status**: Ratified
**Date**: 2027-01-02
**Scope**: S02 items 49, 52, 64 (new, waiting in `docs/project-document-changes.md`), the unpaid-balance alert of 53, and the debt emails of 11
**Approved by**: Monty (project owner), 2027-01-02

This is the third of five Phase 3 parts (see Spec 12).

## Summary

The app reacts to Stripe disputes. A lost one becomes a debt when the guest has stayed. Managers see debts and disputes and can write a debt off. A Supervisor or higher can check out a guest who has not paid. A guest with a debt gets an email and can pay it online. Four parts, each on its own branch: two backend, then two frontend.

**New packages**: none

## Language

- **Dispute**: a guest asked their bank to take a card payment back, and the bank has not decided.
- **Lost dispute**: the bank sided with the guest. The hotel no longer has that money.
- **Debt**: what a guest still owes after check-out, one `outstanding_balances` row per reservation. While it is `OPEN`, that email cannot book at any branch.
- **Write-off**: a Manager or Super Admin forgives a debt, with a reason. The block ends and no money moves.
- **Mark as paid**: staff record money they received, in the existing Record payment dialog. The debt settles itself when nothing is owed.
- **Kept amount**: as in Spec 13, the bill minus approved goodwill, never below 0; 0 for a Cancelled or No Show booking.
- **Amount owed**: kept amount, minus what was written off, minus the money held, never below 0. Money under an open dispute counts as held.
- **Money that can go back**: the money held above the kept amount, taken only from payments without an open dispute. What was written off never adds to it.
- **Lost money** of a payment: the sum of its lost disputes, at most its amount minus its refunds. So the money held of a payment is never below 0. Every calculation of what is left of a payment takes it off.
- **Paid**: as shown to guests and staff, includes money under an open dispute and leaves out lost money.
- **Stopped refund**: a card refund that did not go out because of a dispute. Its row is `FAILED` with a dispute code of Stripe.

## Decisions (owner, 2027-01-02)

1. Disputed money counts as paid until the bank decides, and is never refunded in that time. Reason: otherwise a guest in house owes the money again and could pay twice.
2. When the hotel wins, what the guest is still owed goes back automatically.
3. When the hotel loses after check-out, the loss becomes a debt. Before check-out the booking stays and shows the amount as unpaid.
4. Every debt that opens or reopens sends the guest one email with a private link that works for 30 days and lets them pay by card.
5. A lost dispute reopens a debt that was written off, for the new amount only.
6. A Supervisor or higher can check out a guest who owes money, with a reason, whatever the payment option.
7. One new column, `outstanding_balances.written_off_minor`.
8. A refund that goes out after a dispute ended sends the guest one short email. Reason: no earlier email could promise it.

## Requirements

**Part 1, debts (backend)**

- AC-1: A Supervisor, Manager or Super Admin checks out a guest who owes money, with a reason of 1 to 255 characters, whatever the payment option. A Receptionist who sends a reason gets 403. Without a reason the answer is 409 `BALANCE_OWED`, as today. A pay-after-checkout guest needs no reason and is checked out as today.
  Proof: integration test: every role, reason missing, empty, 255 and 256 characters, both kinds of payment option, another branch 404.
- AC-2: That check-out opens the debt, blocks the email at every branch, notifies the Managers and moves the room to Cleaning. The audit entry holds the reason. The reason is never sent to the guest.
  Proof: integration test: debt row, a refused booking at another branch, the notice, the room status, the audit entry and the email text.
- AC-3: A Manager lists the debts of their own branch. A Super Admin lists those of any branch. A Receptionist or Supervisor gets 403, signed out 401.
  Proof: integration test for each role and for the other branch.
- AC-4: A Manager (own branch) or Super Admin writes off an `OPEN` debt with a reason of 1 to 255 characters. The block ends and no payment row changes. One audit entry `BALANCE_WRITTEN_OFF` holds the amount and the reason. Another branch gets 404. A request without the CSRF token gets 403.
  Proof: integration test, with a booking by the same email before and after.
- AC-5: The request sends the amount that the manager saw. A different amount now gets 409 `AMOUNTS_CHANGED`; a debt that is no longer open gets 409 `BALANCE_CLOSED`. Of two at the same moment one is saved. An open online payment is closed at Stripe first; when it has already gone through, nothing is written off.
  Proof: integration test with parallel requests, a changed amount, and an online payment that is open or already paid.
- AC-6: A written-off amount is never owed again and never goes back to the guest.
  Proof: integration test: bill 10,500, paid 10,000, 500 written off, then a charge of 500 is voided: owed 0 and no refund. Then a bank transfer of 500 arrives: it goes back from that transfer, as every surplus does today (Spec 09 AC-25).
- AC-7: A debt that opens or reopens sends one email with the booking number, the amount, how to reach the hotel, and the link, in the language of the booking. It names no reason and no dispute. At check-out the bill email carries these instead of a second email. A bill that is sent again while the debt is open, as after a voided charge, carries the amount and a new link too. No email when a debt is settled or written off.
  Proof: integration test for check-out with and without charges, a charge voided while the first bill still waits, a correction and a lost dispute; the four languages exist.
- AC-8: The link works for `app.booking.manage-link-grace` (30 days) from the moment the email is queued, also long after the stay. After check-out a guest can pay online only while the debt is open, and only the full amount owed. Otherwise the answer is `BOOKING_CLOSED`, as today.
  Proof: integration test: last moment before and first moment after expiry; debt open, settled, written off and never made.
- AC-9: When the payment arrives, the debt settles and the block ends. The same Stripe event twice changes nothing more.
  Proof: integration test with the event sent twice.
- AC-10: A correction of a desk payment after check-out can leave any guest with a debt. Today this is refused for a guest who did not choose pay after checkout. A debt that was written off reopens for the new amount only.
  Proof: integration test for both payment options and for a written-off debt.

**Part 2, disputes (backend)**

- AC-11: A new dispute makes one `payment_disputes` row, sets the payment to `DISPUTED` and notifies the Managers of the branch (`DISPUTE_OPENED`). Repeated events and events in any order end in the same state. A dispute that is closed never opens again, and a won one never becomes lost, also when an older answer of Stripe is saved late.
  Proof: integration test: every event sent twice, closed before created, and an open state saved after a closed one.
- AC-12: While a dispute is open the amount owed does not change, the guest can check out, and there is no debt, block or email because of it. The money still shows as paid, and the guest page never says that it is being refunded.
  Proof: integration test: a guest in house with a full payment under dispute checks out with 0 owed; the payment status stays Paid on the staff pages and on `/manage`.
- AC-13: Money under an open dispute never goes back: not by a cancellation, no-show, early check-out, stay change, void or goodwill. Other payments of the booking still do. Goodwill is at most the money held without disputed payments. A card refund that is waiting when the dispute opens, or that Stripe refuses or fails because of it, becomes a stopped refund. It is not sent, and the guest is not told that it failed, also when Stripe's refusal comes before the dispute event.
  Proof: integration test: a booking with a disputed and a normal payment, for each of these ways; a waiting refund, one that Stripe refuses and one that Stripe fails later send no guest email. Goodwill above the undisputed money gets `GOODWILL_TOO_LARGE`.
- AC-14: When a dispute ends, won or lost, stopped refunds are sent again first, each with its own reason and approval, as far as money can go back. For a Cancelled or No Show booking, and after check-out, the rest that can go back follows. For an open booking it waits for the check-out, as an overpayment does today. Each amount goes back exactly once. A refund that failed for another reason stays with the desk. The guest gets one email with the booking number and the amount that goes back, in the language of the booking. It does not mention the dispute. No email when nothing goes back.
  Proof: integration test: cancelled, no-show, early check-out, a stopped goodwill refund, a voided charge of a guest in house, and the closing event sent twice and in parallel: one refund and one email. Two examples with 10,000 paid and 8,000 lost: after an early check-out with a bill of 6,000 and 4,000 waiting, nothing goes back and the guest owes 4,000; for a cancelled booking with 10,000 waiting, 2,000 goes back.
- AC-15: When the hotel loses after check-out and money is owed, the debt opens, or reopens when it was settled or written off. A debt that is already open changes its amount. Example: bill 10,500, 500 written off, the 10,000 payment lost: owes 10,000.
  Proof: integration test for no debt before, open, settled and written off.
- AC-16: When the hotel loses before check-out, the booking stays and shows the unpaid amount. A Cancelled or No Show booking never gets a debt.
  Proof: integration test for Pending, Approved, in house, Cancelled and No Show.
- AC-17: When only part of a payment is disputed, only that part is lost. The rest still counts and can go back after the dispute ends. When Stripe refuses that refund, it is a failed refund like any other: the guest is told, and the desk can record it as returned by cash or bank transfer.
  Proof: integration test: 4,000 of 10,000 lost; the amount owed, the refund after a cancellation, and the record at the desk when Stripe refuses it. Two disputes of 6,000 on 10,000 never make the amount held negative.
- AC-18: A bank inquiry (Stripe status `warning_*`) makes no row and no notice. When it becomes a dispute, AC-11 applies.
  Proof: integration test.
- AC-19: When Stripe turns a loss into a win later, the dispute becomes `WON`, a debt that is no longer owed settles, and money paid twice goes back.
  Proof: integration test, with the debt open and already paid.
- AC-20: A dispute of a payment that no booking holds sends the Super Admins one `DISPUTE_OPENED` notice per dispute, with the link to the payment in Stripe that orphan refunds already use. No row is made.
  Proof: integration test, with the event sent twice and with different events of one dispute.
- AC-21: A Manager lists the disputes of their own branch, a Super Admin those of any branch; others get 403. The list shows the booking, amount, status, reason and deadline. Evidence is sent in the Stripe dashboard only. The end of a dispute notifies the Managers (`DISPUTE_CLOSED`).
  Proof: integration test for each role and for the other branch.

**Part 3, staff pages (frontend)**

- AC-22: "Outstanding Balances" and "Payment Disputes" of the Manager and Super Admin show real data, with loading, empty and error states, and filters by status. "Mark as paid" opens the existing Record payment dialog of the booking. "Write off" asks for a reason and a confirmation, and shows the new amount after `AMOUNTS_CHANGED`.
- AC-23: The check-out dialog lets a Supervisor or higher continue with a reason when money is owed, and says that the debt blocks the guest's email. A Receptionist reads that a Supervisor can do it.
- AC-24: The booking details show "Disputed" or "Charged back" on a payment. When only a part was lost, they show that amount.
  Proof for AC-22 to AC-24: Playwright test with mocked API answers, for each role.

**Part 4, guest pages (frontend)**

- AC-25: `/manage` and `/manage/payment` let a guest pay after check-out while a debt is open, and only then. Neither page mentions a dispute. What is being refunded comes from the server and is no longer worked out on the page.
  Proof: Playwright test: debt open, settled, and no debt.

**All parts**

- AC-26: `./mvnw verify`, `pnpm build` and `pnpm lint` pass, every new text exists in the four languages, and the dispute path is tried once in Stripe test mode: one dispute won and one lost.

## Feature design

### Where every value comes from

| Value | Source | Status |
| --- | --- | --- |
| Dispute amount, reason, reply deadline, status | Read from Stripe again on every dispute event | Decided |
| Payment that is disputed | The dispute's PaymentIntent id, matched to `payments` | Decided |
| Money lost of a payment | Sum of its `LOST` disputes, at most its amount minus its refunds | Decided |
| Reason of a refund after a dispute | A stopped refund keeps its own; otherwise the reason that the booking closed with, or `EARLY_CHECKOUT` after check-out | Decided |
| "Being refunded" on `/manage` | The refunds on their way or waiting at the desk (`PaymentService.waitingRefundsMinor`). A card refund that failed is not in it: the page tells it on a line of its own | Decided |
| Amount owed | Computed, see Language. Never read from `amount_minor` for an open debt | Decided |
| `outstanding_balances.amount_minor` | The amount owed when it opened or last reopened | Decided |
| `written_off_minor` | Grows by the amount owed at each write-off | Decided |
| Who wrote off, when, why | Session, injected `Clock`, typed reason | Decided |
| Debt email address and language | `guest_email`, `guest_locale` of the reservation | Decided |
| Link lifetime | `app.booking.manage-link-grace`, from now instead of from check-out | Decided |
| Notice recipients | Active Managers of the branch; Super Admins when there is no booking | Decided |
| Page size | 20 rows, 100 at most | Assumed |

### Data changes

`V9` and `V10`, apart so that neither holds the lock of two busy tables, each with the lock timeout of `V7`:

- `V9`: `outstanding_balances.written_off_minor bigint NOT NULL DEFAULT 0 CHECK (written_off_minor >= 0)`
- `V10`: `DISPUTE_CLOSED` added to `notifications_type_check`

No other table changes. A reopened debt clears `written_off_by_id`, as its CHECK demands; the audit log keeps who wrote it off.

### Dispute status

| Stripe says | `payment_disputes` | Payment |
| --- | --- | --- |
| `warning_*`, or `prevented` with no row yet | no row | unchanged |
| `needs_response`, `under_review`, `appeal_*`, or an unknown value | `OPEN`; a `LOST` or `WON` row stays as it is, also during an appeal | `DISPUTED`; unchanged when the row stays |
| `won`; `warning_closed` or `prevented` with a row | `WON`, also from `LOST` | `SUCCEEDED` |
| `lost` | `LOST`; a `WON` row stays | `CHARGED_BACK` when its amount minus refunds minus lost money is 0, otherwise `SUCCEEDED` |

- A payment stays `DISPUTED` while any of its disputes is open.
- A part-lost payment returns to `SUCCEEDED` because the `check_refund` trigger refuses a refund of any other status. What was lost is then read from the dispute rows.
- The dispute row stores at most the payment's amount, because the `check_dispute` trigger refuses more.
- Held money of a payment is its amount minus its refunds minus its lost money, for `SUCCEEDED`, `DISPUTED` and `CHARGED_BACK` alike.

### API surface

All under `/api/v1/staff`, money in minor units. Lists take `status`, `page`, `size`, and `branchId` for a Super Admin.

| Route | Request | Who |
| --- | --- | --- |
| `POST /reservations/{id}/check-out` | as today, plus `"unpaidReason": "..."`, left out when nothing is owed | Receptionist and higher; the reason only Supervisor and higher |
| `GET /outstanding-balances` | none | Manager, Super Admin |
| `POST /outstanding-balances/{id}/write-off` | `{"amountMinor": 50000, "reason": "..."}` | Manager, Super Admin |
| `GET /disputes` | none | Manager, Super Admin |

```json
{"id": "...", "reservationId": "...", "reservationNumber": "MNL-7K2P", "guestEmail": "a@example.test",
 "amountMinor": 50000, "currency": "PHP", "status": "OPEN", "openedAt": "2027-01-02T08:15:00Z",
 "resolvedAt": null, "writtenOffBy": null, "writeOffReason": null}
```

```json
{"id": "...", "reservationId": "...", "reservationNumber": "MNL-7K2P", "amountMinor": 1000000,
 "currency": "PHP", "status": "OPEN", "reason": "fraudulent", "evidenceDueBy": "2027-01-16T23:59:59Z",
 "openedAt": "2027-01-02T08:15:00Z", "closedAt": null}
```

`amountMinor` of an open debt is the amount owed now, of a settled one the amount it was last opened with, and of a written-off one `written_off_minor`. Open debts come oldest first, open disputes by nearest deadline, closed ones newest first, then by id. `GET /manage/booking` gains `canPayOnline` and `refundingMinor`. The payments of the booking details gain `lostMinor`.

| Error | Status | The screen says |
| --- | --- | --- |
| `BALANCE_OWED` | 409 | The guest still has to pay, or a Supervisor can allow it |
| `AMOUNTS_CHANGED` | 409 | The amount changed; shows the new one |
| `BALANCE_CLOSED` (new) | 409 | The debt was already paid or written off; the list reloads |
| `PAYMENT_DISPUTED` | 409 | As today |

### Security model

- **S1 who may do what:** yes, AC-1, 3, 4, 21.
- **S2 sign-in:** no change.
- **S3 input:** yes, AC-1, 4. `@StorableText` and length limits.
- **S4 browser:** yes, AC-4. The existing CSRF check covers the new routes.
- **S5 money:** yes, AC-5, 6, 8, 12 to 17, 19.
- **S6 two people at once:** yes, AC-5, 9, 14. The reservation row is locked first.
- **S7 files:** no.
- **S8 other systems:** yes, AC-11. The signature is checked first, and Stripe is read with no transaction open.
- **S9 personal data:** yes, AC-2, 7. The guest's email shows in the debts list, which only Managers and Super Admins see. The link token is stored hashed and never logged.
- **S10 too much:** yes, pages of 100 at most, one email per opening of a debt and one per ended dispute.
- **S11 errors and log:** yes, AC-4. No payload and no email address in the log.
- **S12 packages:** none added.
- **S13 AI:** no.

## Build plan

Merge the backend first. Release all four parts together: without Part 4 the link of the email leads to a page that cannot take the payment.

- [x] Part 1, debts (backend)
  - [x] `V9` and `V10`, the written-off amount wherever the amount owed is worked out (satisfies AC-6)
  - [x] Check-out with a reason, corrections, list and write-off (satisfies AC-1 to AC-5, AC-10)
  - [x] The email, the new link and paying after check-out (satisfies AC-7 to AC-9)
- [x] Part 2, disputes (backend)
  - [x] Held money with disputes, kept apart from money that can go back (satisfies AC-12, AC-13, AC-17)
  - [x] The events, what follows when a dispute ends, notices and list (satisfies AC-11, AC-14 to AC-16, AC-18 to AC-21)
- [x] Part 3, staff pages (satisfies AC-22 to AC-24)
- [x] Part 4, guest pages (satisfies AC-25)
- [ ] All parts (AC-26): the commands, the Stripe test run and the test cases are done (2027-01-02). Open: the texts exist in English only, like the rest of the app

Notes for the builder:

1. **Two amounts.** `ReservationService.keptMinor` decides what goes back; the amount owed also takes off `written_off_minor`. Keep both in one place. The callers that work out a balance are in `CheckOutService`, `DeskActionService`, `ManageBookingService`, `StaffReservationService`, `StayChangeService` and `ApprovalService`.
2. **Two kinds of held money.** `PaymentService.heldOfEach` serves both the balance and the refunds today. The balance needs disputed money in it, the refunds need it out. The guest texts that say what goes back follow the refunds. Lost money also comes off in `leftMinor`, `repeatable`, `returnedAnotherWay` and `totals`. The `check_refund` trigger does not know it, so the service checks it under the lock.
3. **After a dispute ends**, call one method under the reservation lock, only when the row changes from `OPEN` to `WON` or `LOST`, or from `LOST` to `WON`: refund (AC-14), then settle, open or reopen the debt. Before it, look up at Stripe each stopped refund without a Stripe id, as `recordIfStripeHasIt` does, so a lost answer is not paid twice.
   - Dispute codes: `charge_disputed`, `refund_disputed_payment` and `charge_for_pending_refund_disputed`. They make a stopped refund, unless the payment has a closed dispute and no open one; then it is an ordinary failed refund.
   - A stopped refund does not count in `failedAtStripe`, or the money would wait at the desk instead of going to the card. `failedRefundMinor` leaves it out.
   - When a dispute opens, turn waiting refunds without a Stripe id into stopped ones under the lock. `RefundJob` skips a refund whose payment is not `SUCCEEDED`, for one it read just before.
   - `checkAtStripe` refuses only while a dispute is open. It compares amounts when one was lost.
4. **Events.** Register `charge.dispute.created`, `updated`, `closed`, `funds_withdrawn` and `funds_reinstated`. Stripe does not promise their order, so each one only says which dispute to read again.
5. **A dispute before its payment.** When no payment row matches and the event is less than an hour old, answer 500 so Stripe sends it again. After that, AC-20 applies. A balance payment row without `paid_at` also means that the payment is not there yet: answer 500 until it is, or the late payment event would overwrite the dispute.
6. **The link.** `ManageTokenService` counts from the check-out date; add one that counts from now. Early check-out moves the expiry of live links, so make the new link after that.
7. **Write-off** reuses `changeWithoutOpenPayment`.
8. **Test mode.** Stripe lists test cards that open a dispute or an inquiry, and the evidence texts `winning_evidence` and `losing_evidence` that decide it. Also try a refund of the rest of a partly lost payment: Stripe's pages do not say whether it accepts one (read 2027-01-02). Tried on 2027-01-02: test mode accepts it. Check the card numbers on https://docs.stripe.com/testing#disputes when building.

## Assumptions

- Goodwill already given stays given when the payment is disputed later. This confirms the assumption of Spec 13.
- When a charge is voided after its amount was written off, the written-off amount stays as it was. In a later lost dispute the guest then owes that much less.
- A dispute for more than the payment counts as the whole payment. Stripe can dispute the full amount of a payment that was partly refunded; what the hotel then loses above the money held is not added to the debt. One in another currency is not saved: it is logged as an error and answered with 500, so a person looks at it.
- A debt has no due date, no interest and no reminder email.
- After 30 days the link no longer works. The guest can still open the booking through booking history and pay there, or pay at the hotel.

## Out of scope

- Sending evidence from the app.
- Chargebacks on a card machine at the desk (`CARD_EXTERNAL`): they happen outside the system.
- Stripe's dispute fee. It is not charged to the guest and not shown.
