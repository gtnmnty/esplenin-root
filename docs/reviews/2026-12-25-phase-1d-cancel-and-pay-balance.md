# Review, Phase 1d cancel and pay balance (merged to main), 2026-12-25

**Reviewed by**: Opus 5.6 (author model not stated to the reviewer)
**Scope**: 42 files (27 backend, 15 frontend), merged commits vs the merge bases: backend `bf06b8b..9de3b8f`, frontend `4a4976a..1a90ee1`
**Verdict**: Approve with nits
**Status**: all five Minors fixed and merged on 2026-12-26 (backend PR #62, frontend PR #43). The nits are left as they are.

## Summary
Phase 1d lets a guest cancel a booking from the private link and pay the remaining balance on `/manage/payment`. I traced cancel, payment start, webhook and refund job through the code with their locks and transaction boundaries. While Stripe keeps delivering its events, I found no way to charge a guest twice, to refund a payment twice or too much, or to keep money for a cancelled booking. There are no Blockers and no Majors.

The five Minors: two texts say "not charged" when the app does not know it, a payment whose success event never arrives is not repaired even when Stripe has already told the app it was paid, a dead payment can leave the page in a loop, and the new `/book` reset can delete what a guest typed for a second booking.

Nothing was run for this review: no test, build or app run. Every statement comes from reading the code, the spec, the migration and the local Next.js sources.

## Minor

### 🟡 The cancellation email says "Nothing was charged" when the app does not know that, `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/ReservationService.java:234`
**Problem**: `cancel` leaves the amount out of the email when the refund sum is 0, and the template then prints "Nothing was charged, so there is nothing to refund." (`i18n/email.properties:25`). The sum is also 0 when an open payment could not be closed: `closed` is null (Stripe did not answer) or `processing`.

Failing sequence:
1. An unpaid booking has an open balance payment. The guest pays it and Stripe charges the card.
2. Before the success event arrives, the guest cancels in another tab. The cancel call to Stripe times out, so `closed` is null.
3. The booking is cancelled, the payment row stays `PENDING`, no refund row is made, and the email says that nothing was charged.
4. The event arrives, the payment is recorded and refunded. The spec sends no email for a late refund.

With a down payment the email gives only the down payment as the refund, which is too low.
**Why it matters**: The guest has a charge on the card and a written statement from the hotel that there was none. The money does come back, but nothing tells the guest. The case is rare: it needs a payment and a failed Stripe call within a short time. `ac20_aPaymentThatCannotBeClosedDoesNotStopTheCancellationAndIsRefundedLater` checks that the amount is missing, so the tests accept this text today.
**Suggested fix**: When there was an open payment and Stripe's answer was not `canceled` or `succeeded`, pass a flag to the template and print a third text, for example "If a card payment was still going through, it is refunded automatically." This is not the known tracker point about this email, which is about disputed or already returned money and cannot happen yet. This case can happen now.

### 🟡 The payment page can say "You were not charged" after a charge in another tab, `frontend/features/booking/manage-payment.tsx:164`
**Problem**: `notCharged` is true when this page had no unclear try and the paid amount and payment status did not change since the first read. A payment that Stripe has taken but the app has not recorded changes neither value.

Failing sequence:
1. Tabs A and B both show `/manage/payment` for the same booking. They hold the same PaymentIntent.
2. The guest pays in tab A. Stripe charges the card.
3. The guest cancels before the event arrives, and Stripe does not answer the cancel call. The booking is `CANCELLED` and the paid amount is unchanged.
4. The guest presses Pay in tab B. The check reads `CANCELLED`, both values are equal, and the page says "You were not charged."

**Why it matters**: AC-28 allows this text only when it is certain. The browser cannot know about the other tab, and the API does not tell it that a payment is still open. It needs the same rare Stripe failure as the finding above.
**Suggested fix**: Let the server decide. It knows whether a cancelled booking still has a `PENDING` card row. A field in the manage response could say so, and the page would then use the "is refunded automatically" text. Without an API change, always show that text for a closed booking.

### 🟡 Nothing repairs a paid balance when its event never arrives, `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/ManageBookingService.java:95`
**Problem**: Two paths depend only on the webhook.
- Payment start: `reuse` reads the PaymentIntent, sees `succeeded`, and returns it without recording it. The page then waits 60 seconds for a change that does not come. Each reload does the same.
- Cancellation: when Stripe does not answer, the row stays `PENDING` on a cancelled booking. No job looks at such a row again.

Failing sequence for the second path: the guest pays, the webhook endpoint is broken (wrong secret or wrong API version), the guest cancels, and the cancel call times out. Stripe later stops repeating the event. The guest has been charged, has no booking and gets no refund. The email said that nothing was charged.
**Why it matters**: This is real money kept without a booking, and only log lines show it. It needs two failures. In the first path the booking keeps showing a balance that was paid, so the hotel may ask for it again. The spec accepts that the row can stay `PENDING` for good because "it counts for nothing", but that is only true when it was never paid. The general problem is a known open question of Phase 1c (nothing looks for paid intents the webhook never booked). It is easier to solve here, because a row with the PaymentIntent id exists.
**Suggested fix**: In `reuse`, when Stripe says `succeeded`, record the payment under the reservation lock, as the cancellation already does with `markPaid`. For cancelled bookings, let a small job read the PaymentIntent of every `PENDING` card row on a closed booking, and cancel it, or record and refund it. Decide on the job before live keys are used.

### 🟡 A payment that Stripe has closed can leave the page in a loop, `frontend/features/booking/payment-form.tsx:186`
**Problem**: Before the card form is drawn, the page reads the PaymentIntent. It handles only a paid one. For the status `canceled` it draws the form anyway. I expect Stripe's form to refuse a closed PaymentIntent and report `loaderror`, but I could not confirm this locally.

Failing sequence:
1. Tab B opens `/manage/payment`. The booking is open and the start call returns a client secret.
2. While Stripe's script loads, the guest cancels in tab A. The PaymentIntent is closed at Stripe.
3. Tab B reads `canceled`, draws the form, gets `loaderror` and shows "The card form could not load. Check your connection and try again."
4. "Try again" only draws the form again with the same closed secret, so it can never work. The page never says that the booking was cancelled.

**Why it matters**: Nobody is charged, and a reload repairs it. The text blames the connection, and the state that AC-28 asks for is not shown. The window is a few seconds. No test covers a `canceled` status at load: the stand in for Stripe is only given unpaid, `succeeded` and `processing` there.
**Suggested fix**: On `canceled` at load, do what a failed charge already does: read the booking again, show the closed state, or start a new payment.

### 🟡 "Back to your details" empties the form on the second booking in a tab, `frontend/features/booking/book-form.tsx:163`
**Problem**: The new effect empties `/book` when the tab has finished a booking and the current history entry has no `emptiedFor` mark. The mark belongs to one entry. The "Back to your details" control on `/book/payment` is a link (`app/book/payment/page.tsx:46`), so it makes a new entry. Next.js writes a new entry without the custom state (`app-router.js:95`), so the mark is missing.

Failing sequence:
1. A guest finishes one booking. The tab counts 1.
2. In the same tab the guest starts a second booking, fills in the details and goes on to `/book/payment`.
3. The card service is unavailable. The page advises going back to the details. The guest presses "Back to your details".
4. Next.js brings back the kept page with its values. The effect runs again, finds no mark, and clears the form, the draft and the accepted policies.

The browser's own Back button works, because it returns to the marked entry.
**Why it matters**: The guest loses everything typed for a booking that is not finished. No money is involved. For a first booking the values are kept, so the behavior is also inconsistent. The new test covers only one finished booking followed by the browser's Back.
**Suggested fix**: Do not tie the mark to the history entry alone. For example, also keep the last cleared count in the mounted form, and skip the reset when this form was already emptied for that count. Add a test with a finished booking, a second filled form, and the "Back to your details" control.

## Nits
- ⚪ `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/ManageBookingService.java:92`, one start can make several Stripe calls in a row (read, cancel, read, create), and each can wait about 47 seconds. The browser gives up after 30. The page shows the unavailable state correctly, but each "Try again" adds another waiting request. Phase 1c accepted the same limit for one call (Spec 03, decision 12).
- ⚪ `frontend/features/booking/manage-api.ts`, `cancelBooking` waits 90 seconds, but the Next.js development proxy cuts a request after 30 (`proxy-request.js:37`). In development a slow cancellation therefore ends in "We could not confirm the cancellation", which is a correct text. Check the limit of the production proxy and NGINX on staging, or the long wait has no effect there either.
- ⚪ `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/ManageBookingService.java:54`, `reservations` calls `payments.StripeGateway` directly in two services now. The project rule is that features meet through each other's service. The Phase 1c review noted it and it was left on purpose. With close, read and create for a balance, a method group on `PaymentService` would now carry real logic.
- ⚪ `frontend/app/history/[token]/page.tsx:227` (not changed here), the history page opens `/manage#token=...` with a client navigation. A guest who comes from a payment page through the top bar still has Stripe's script in the document, which decision 4 wants to avoid. The page shows sample data today. Use a full page load when Phase 1e builds it.
- ⚪ `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/ManageBookingController.java:13`, the comment still describes only the manage view of Spec 02. The class now also cancels and starts payments.

## Strengths
- The order of a cancellation is right. Stripe is asked first with no transaction open, then one transaction locks the reservation and checks everything again. A payment that started meanwhile is noticed and the steps run again, at most three times.
- Double refunds are blocked at three levels: the reservation lock, a sum that counts waiting and succeeded refunds, and the `check_refund` trigger. A payment recorded by the cancellation is ignored when its event arrives, because `paid_at` is set.
- The client secret is returned only after the row is saved, or found saved, so a payable PaymentIntent always has a row. The key made from the count, taken before the open row is read, gives two calls at once the same PaymentIntent.
- Locks are taken in one order (reservation, nights by date, payments), and it fits the order of a new booking and of the inventory job. I found no circle.
- A refused cancel is answered by reading the PaymentIntent, not by guessing from an error code.
- The token is in no address on the payment page. A page that the browser brings back whole, a frozen check, a late answer for another link and a double click are all handled and tested.
- The cancel dialog says "could not be cancelled" only when the API itself said so, and otherwise reads the booking again.

## Test coverage
Backend: `BalancePaymentTests` and `CancelBookingTests` cover AC-1 to AC-23 with real commits, signed events and a Stripe stand in that replays idempotent answers. The races are tested in both orders: cancel against start, cancel against event, two events, two starts and two cancellations. Each test also checks that no Stripe call runs inside a transaction. I read the race, late payment and email tests in full, and the others by name.

Frontend: `manage-pages` and `manage-payment-pages` cover AC-24 to AC-32 with a replaced Stripe.js. `card-booking-flow` runs by hand with real test cards. I did not review the owner's open edit in that file.

Gaps:
- The text of the cancellation email when Stripe did not confirm the closing (first Minor).
- A charge in another tab before "You were not charged" (second Minor).
- A payment start that finds a `succeeded` PaymentIntent whose event never comes (third Minor). The existing test expects that the PaymentIntent is returned and nothing else.
- A PaymentIntent that is already `canceled` when the form loads (fourth Minor).
- A second booking in the same tab with "Back to your details" (fifth Minor).

## Spec notes
These follow the spec, so they are not findings:
- A booking can still be cancelled with a full refund after its stay, for as long as the link works (30 days after check out), because check in does not exist yet. The spec accepts this until Phase 2. It must not reach real guests before then.
- A refund that fails still shows "is being refunded", and only the log reports it.
- A late payment on a No Show booking also returns the down payment, because everything still held is refunded.
- When staff can record cash (Phase 2), a guest with an open card form could pay a balance that was just paid at the desk. The page checks before it charges, but the server closes the old PaymentIntent only at the next start. Phase 2 should close it when it records a payment.

Known in the tracker already, and I agree with them: the rare replay of a closed PaymentIntent when a balance returns to the same amount within 24 hours, and the plain card form after a 3-D Secure check that leaves the page.

Could not confirm: what Stripe's card form does with a PaymentIntent that is already closed, and the request time limit of the production proxy.
