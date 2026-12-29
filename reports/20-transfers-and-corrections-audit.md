# Audit Report — Transfers and corrections (Phase 2c, round 2)

Audited folder: `hotel-reservation/` (`feature/28-correct-records`, commit `8a1aeee`) and `frontend/` (`feature/28-transfers-and-corrections`, commit `dc498e7`)
Date: 2026-12-29
Files reviewed: 45 changed production files (34 backend, 11 frontend). Also the reservation, check-out, webhook, outbox and security code they rely on, the V1 and V3 triggers, and the sources of the Cloudinary Java library 2.8.0. The local `frontend` `main` is behind, so that diff also holds the round 1 charges. Report 19 covers those, and they were not audited again.

Nothing was run. "Confirmed" means confirmed by reading the code. Paths below are under `/api/v1/staff/reservations`, and backend files are under `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/` unless written in full.

## Summary

| Severity | Count |
| --- | --- |
| Critical | 0 |
| High | 0 |
| Medium | 2 |
| Low | 4 |
| **Total** | 6 |

| ID | Severity | File:line | Problem | Suggested fix |
| --- | --- | --- | --- | --- |
| M-1 (A-1) | Medium | `payments/RefundService.java:252-259`, `reservations/ReservationService.java:355-359` | A debt opened by a correction stays `OPEN` for good when a card refund fails later | Work the debt out again after a failed refund |
| M-2 (A-2) | Medium | `reservations/DeskActionService.java:569-581`, `payments/PaymentService.java:370-378` | After a correction, a failed card refund can be larger than what is still owed to the guest, and then no part of it can be returned in the app | Allow a record of the part above the bill (owner decision) |
| L-1 (A-3) | Low | `payments/PaymentService.java:386-403`, `reservations/DeskActionService.java:505-520` | A correction cancels refunds of other payments and tells nobody | Name them in the audit entry and in the result |
| L-2 (A-4) | Low | `hotel-reservation/deploy/nginx/default.conf.template:14` | The 6 MB limit applies to every endpoint, public ones too | Limit it to the payments path |
| L-3 (A-5) | Low, Unconfirmed | `payments/CloudinaryClientGateway.java:87-95` | The signature in a receipt link may also work for other Cloudinary calls | Try it, then choose |
| L-4 (A-6) | Low | `frontend/messages/en/booking.json:765, 769` | `/manage` tells a guest who paid by transfer that they "paid at the hotel" | Use the wording of the email |

Issues in `.loop/findings.md` are not repeated. L-2 is about how T-3 was fixed.

## Critical

None found

## High

None found

## Medium

### M-1 — A debt opened by a correction can never be settled when a card refund fails afterwards

- **Category:** Functionality (money)
- **Location:**
  - `payments/RefundService.java` lines 252-259 (`fail`)
  - `reservations/ReservationProblemListener.java` lines 31-51 (`refundFailed`)
  - `reservations/ReservationService.java` lines 355-359 (`settleDebt`)
  - `reservations/CheckOutService.java` lines 145-158 (`afterCorrection`)
- **Status:** Confirmed by reading, not run
- **Problem:** `afterCorrection` counts a card refund that is still on its way as returned money. If Stripe later reports that refund as failed, the hotel holds the money again and the balance falls. `settleDebt` is called after a payment, a void and a refund correction, but never after a failed refund. The listener only sends the notice and the email.

  How it fails, for a pay-after-checkout guest with two nights at 500.00:
  1. Staff record 200.00 cash by mistake (C).
  2. The guest pays the other 800.00 online (P1). The money held is 1,000.00.
  3. The guest leaves a night early. The bill is 500.00. Check-out refunds 500.00, all from P1, the newest payment (R, `PENDING` at Stripe).
  4. A Supervisor corrects C. Held is now 300.00, so 200.00 is owed. A card refund on its way cannot be kept, so a debt of 200.00 opens and the email is blocked.
  5. The bank rejects R. Held is 800.00 and the balance is 0. The debt stays `OPEN`.

  Nobody can end it in the normal way:
  - Cash and card are refused, because any amount is above a balance of 0.
  - Recording R or sending it again is refused, because the hotel would then hold less than the bill.
  - Nothing is left to correct.

  The guest owes nothing and still cannot book at any branch.

  Medium and not High: it needs an early check-out, a correction and a rejected refund on one booking. No test covers a card refund that fails after a correction. `ac17_newestFirstAcrossSeveralPaymentsAndCardRefundsStay` stops while it is still waiting.
- **How to fix it:**
  1. After a refund failure is committed, lock the reservation and work the debt out again.
  2. Do it after the commit, not in the existing listener. That one runs while the refund row is locked, and `correctRefund` locks the reservation first, so locking the reservation there could deadlock.
  3. Add a test with the five steps. Expect `SETTLED` and one `BALANCE_SETTLED` entry by the system.
- **Solution:** in `ReservationProblemListener`, with `ReservationService reservationService` as a new final field.

  Before: no code reacts to the money.

  After:
  ```java
  // A failed refund is money held again, which can be all a guest who has left still owed (Spec 09 AC-17). After the
  // commit: the event holds the refund's row, and the desk locks the reservation before it.
  @TransactionalEventListener
  @Transactional(propagation = Propagation.REQUIRES_NEW)
  void settleDebtAfter(RefundFailedEvent event) {
      reservations.findAndLock(event.reservationId())
              .ifPresent(reservation -> reservationService.settleDebt(reservation, null));
  }
  ```
  `TransactionalEventListener` comes from `org.springframework.transaction.event`. Known limit: if the app stops between the commit and this step, the debt stays open. This code was not compiled.

### M-2 — After a correction, money owed to the guest can be stuck behind a failed card refund that is too large

- **Category:** Functionality (money)
- **Location:**
  - `reservations/DeskActionService.java` lines 569-581 (`settleRefund`) and 505-520 (`correctPayment`)
  - `payments/PaymentService.java` lines 271-286 (`recordRefund`, always the full amount) and 370-378 (`correctPayment`)
- **Status:** Confirmed by reading, not run
- **Problem:** After check-out, a failed card refund can only be recorded or sent again for its whole amount, and only if the hotel then still holds the bill. A payment correction lowers the money held but leaves the failed refund at its old amount.

  How it fails, for a guest with any payment option:
  1. Steps 1 to 3 of M-1: cash 200.00 by mistake, 800.00 online, bill 500.00 after an early check-out, card refund R of 500.00.
  2. R fails. Held is 1,000.00.
  3. A Supervisor corrects the cash. Held is 800.00 against a bill of 500.00. Nothing is owed, so the correction is accepted.
  4. The guest is now due 300.00. The page offers "Record refund" for R, but 800.00 - 500.00 is below the bill, so the server always answers 409 `REFUND_NOT_REPEATABLE`. Sending it again is refused the same way.

  The 300.00 stays with the hotel. If the desk hands it over anyway, the app has no place to record it. `/manage` keeps showing 300.00 as a failed refund.

  AC-18 accepts the refusal itself ("as today"), and it is right when nothing is due. What the spec does not cover is a refund of which only a part is still due. Before this round only a void could lower the amounts after check-out, and that path spares failed refunds.
- **How to fix it:** this needs an owner decision, because a record would then differ from the failed refund it stands for.
  1. Recommended: after check-out, let "Record refund" return `min(failed amount, held - bill)`, and refuse only when that is 0 or less. The V3 trigger already allows a smaller amount.
  2. Show that amount in the answer and in the dialog, so staff confirm the real sum.
  3. Keep "Refund again" for the full amount only.
  4. If the owner prefers no change, add the case to "Known limits" in Spec 09.
  5. Add a test with the steps above.

## Low

### L-1 — A correction cancels refunds of other payments and tells nobody

- **Category:** Functionality (audit trail)
- **Location:**
  - `payments/PaymentService.java` lines 386-403 (`keepFromWaitingRefunds`)
  - `reservations/DeskActionService.java` lines 510-515
  - `frontend/messages/en/staff.json`, `correctPaymentText` and `done.correctPayment`
- **Status:** Confirmed by reading
- **Problem:** AC-17 wants these refunds canceled, and that works. But:
  - The `PAYMENT_CORRECTED` entry names only the corrected payment. The canceled refunds have no audit entry. Only the smaller new one gets `REFUND_ISSUED`.
  - The dialog says "a waiting refund of it is canceled". It does not say that refunds of other payments can go too, and the result does not say it either.

  A colleague who has just sent such a refund by bank finds the row gone and cannot record it. Nothing shows who canceled it. The row keeps only the typed reason.
- **How to fix it:**
  1. Let `keepFromWaitingRefunds` return the ids it canceled.
  2. Write the audit entry after that call, with those ids under `canceledRefunds`.
  3. Add one sentence to `correctPaymentText`: "If money is then owed, waiting refunds of other payments are canceled too, as far as needed."

### L-2 — The 6 MB body limit applies to every endpoint

- **Category:** Security (denial of service)
- **Location:** `hotel-reservation/deploy/nginx/default.conf.template` line 14
- **Status:** Confirmed by reading
- **Problem:** The fix of T-3 sets the limit for the whole server. Public JSON endpoints such as `POST /checkout-intents`, `/auth/sign-in` and `/history/link` took at most 1 MB before and now take 6 MB. The app has no body limit of its own except on the Stripe webhook (256 KB), so signed-out callers can make it read six times as much. The fix does what T-3 needed. It is only too wide.
- **How to fix it:** move the limit to the one path that takes a file. `proxy_set_header` lines are inherited from the server block when a location has none of its own.
- **Solution:**

  Before:
  ```nginx
  client_max_body_size 6m;
  location /api/ {
      proxy_pass http://api:8081;
      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-For $client_ip;
      proxy_set_header X-Forwarded-Proto https;
  }
  ```
  After:
  ```nginx
  proxy_set_header Host $host;
  proxy_set_header X-Forwarded-For $client_ip;
  proxy_set_header X-Forwarded-Proto https;
  # A bank transfer receipt of up to 5 MB (app.cloudinary.max-receipt-size) and what is sent around it
  location ~ ^/api/v1/staff/reservations/[^/]+/payments$ {
      client_max_body_size 6m;
      proxy_pass http://api:8081;
  }
  location /api/ {
      proxy_pass http://api:8081;
  }
  ```
  `ac12_nginxLetsAFiveMegabyteReceiptThrough` still passes, since it only looks for the setting.

### L-3 — The signature in a receipt link may work for more than opening the file

- **Category:** Security
- **Location:** `payments/CloudinaryClientGateway.java` lines 87-95 (`link`)
- **Status:** Unconfirmed. Cloudinary's server was not asked, so it is not known whether it accepts such a request.
- **Problem:** `privateDownload` signs `public_id`, `format`, `type`, `expires_at` and `timestamp`. The library does not sign the action (`download`, `upload`, `destroy`), and the link carries the API key, the signature and the timestamp. If Cloudinary checks only the parameters it receives, someone with a link could send the same ones to `upload` or `destroy`, and replace or delete the receipt. That could be a staff member of any role, or someone who finds the link in the browser history. It might also work after the 5 minutes, because `expires_at` belongs to the download. The receipt is the proof of the payment, so this would matter.

  If Cloudinary refuses it, a stolen link gives only what the spec accepts: the one file, until it expires.
- **How to fix it:**
  1. Upload a made-up file to the test folder and create a link to it. Send that link's parameters to `/image/destroy` and to `/image/upload` with another file.
  2. If both are refused, write that down beside the class comment and close this finding.
  3. If one is accepted, do not give the link to the browser. Let the API fetch the file and send it with `Cache-Control: no-store`. That changes AC-14, so the owner decides.

### L-4 — `/manage` says a transfer was paid at the hotel

- **Category:** Readability (guest text)
- **Location:** `frontend/messages/en/booking.json` lines 765 (`cancelDesk`) and 769 (`refunding`)
- **Status:** Confirmed by reading
- **Problem:** Desk money now includes bank transfers, also from before arrival. The page tells such a guest "You paid {amount} at the hotel". The cancellation email was changed for exactly this reason ("was not paid by card online"), but the page was not.
- **How to fix it:** use the wording of the email.
- **Solution:** only the changed sentences:

  Before:
  ```text
  You paid {amount} at the hotel. The hotel returns it to you by hand.
  Money you paid at the hotel is returned by the hotel, by hand.
  ```
  After:
  ```text
  You paid {amount} another way than by card online. The hotel returns it to you by hand.
  Money you paid another way is returned by the hotel, by hand.
  ```

## Top Priorities

1. M-1 — a guest who owes nothing can stay blocked at every branch, with no way out in the app.
2. M-2 — money due to a guest can become impossible to return or record. It needs an owner decision.
3. L-3 — a short try against the test account decides whether a link can harm the receipt.
4. L-2 — restore the small limit for the public endpoints before staging.

## Checked and found sound

- **Surplus:** the server works it out under the lock, compares it with what staff confirmed, and refunds it from that same transfer. On a closed booking all of it goes back, with the reason the booking closed with.
- **`keepFromWaitingRefunds`:** newest first, only as far as needed. The cancel is flushed before the smaller refund is inserted, so the trigger accepts it. Card refunds stay.
- **`correctRefund`, `findBehind`, `lookAgain`:** Stripe is asked with no transaction open, and nothing is saved without its answer. The key is cleared and flushed before what Stripe has is saved. If an event comes too early for a refund Stripe does not list yet, the next record asks Stripe again, so the money is not returned twice.
- **Lock order:** the desk locks the reservation, then the failed refund, then its payment. Events lock the failed refund, then the payment, and never the reservation. The fixes of T-5 and T-6 are right.
- **Written off debt:** `openAgain` leaves it as it is, and a test fixes that. The page would then show a balance, cash and card would be refused, and nobody would be told. No code writes a debt off yet, so decide this when that is built.
- **Outside calls:** upload, delete and Stripe calls run with no transaction and no database connection held. After any outcome, the look under the lock decides whether the file goes. A lost commit answer cannot remove the receipt of a saved payment.
- **Access:** role, branch and record owner are checked in the service, and the pages use the same rule as the server. The id of a record of another booking gives 404. The multipart request needs the CSRF header like every other one.
- **Personal data:** the file id is in no log, audit entry, exception or answer. The database driver leaves row values out of its errors (`logServerErrorDetail: false`). The page replaces the file name.
- **Uploads in parallel:** each request keeps up to 5 MB in memory while it waits. With Tomcat's default of 200 threads that is at most about 1 GB, and only signed-in staff can cause it. The library's HTTP client sends at most 5 uploads at once by default. Another one waits up to 10 seconds for a free connection, then gets 503 with nothing saved.
- **Pages:** the tab opens on the click itself, loses its way back, and follows only an `https` link. After a lost answer the same key and the same surplus go again. `AMOUNTS_CHANGED` asks again.
- **Accepted findings:** T-1 and T-2 were judged rightly.
- **Extra code:** nothing beyond the spec was found that is worth removing.

## Not checked

- No tests, builds, servers, Stripe or Cloudinary calls were run, and no `.env` file was opened. Whether the account delivers PDFs is not judged here.
- The three uncommitted page specs (`desk-corrections`, `desk-receipt`, `desk-record-payment`) were read by test name only.
- The open findings T-7 to T-16 were not checked again.
- TC-028-02 and TC-028-04 to TC-028-06 in `context/test-cases.md` still say NOT WRITTEN. The spec asks to update them after each part.

## After the audit (2026-12-29)

- **M-1**: fixed. The debt is worked out again once a failed refund is saved, with a test of the five steps.
- **M-2**: fixed. The owner chose to allow the part that is due (Spec 09 AC-29).
- **L-1**: fixed. The audit entry names the canceled refunds of other payments, and the dialog says that they can go too.
- **L-2**: fixed. Only the path that takes a receipt has the 6 MB limit. NGINX itself was not run.
- **L-3**: closed, no problem. On 2026-12-29 an upload, a rename and a delete with the parameters of a real receipt link were sent to Cloudinary. All got 401, and the file stayed the same.
- **L-4**: fixed with the wording of the email.

A fresh review of these fixes found no Critical or High, two Mediums and three Lows. All are fixed:

- **Medium**: the amount to return could change in the open dialog without a word. The dialog now names the old and the new amount.
- **Medium**: after a correction and a voided charge, the part of a failed refund still due could not be recorded. The test failed on the old code.
- **Low**: a refund that Stripe says was returned already could end a debt, although no money came back. The test failed on the old code.
- **Low**: the NGINX test passed even with a wrong path. It now checks the path of the payments endpoint.
- **Low**: "Refund again" had no name of its own for a screen reader. Two refunds alike in amount and method still share one.
