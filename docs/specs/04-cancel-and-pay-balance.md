# Spec 04 — Cancel and Pay Balance (Phase 1d)

Status: Implemented
Scope items: 14, 15, 11 (the cancellation email)
Date: 2026-12-25
Written from: backend `c400576`, frontend `fde8070`, root `7d00cee`, `stripe-java` 35.0.0 (API version `2026-12-16.endive`)

How to read the tags:

- **[Settled: source]**: the project documents already decide it. The source is named.
- **[Owner, decision N]**: the owner decided it on 2026-12-25. "Owner decisions" lists all five.
- **[Proposed]**: a small choice with no rule in the documents. The owner confirmed the plan that holds it, but did not discuss it separately. It can change during the build without changing the plan.

### What we are building

From the private link, a guest can cancel a booking before check-in and pay the remaining balance by card. Cancelling frees the nights, refunds everything paid and sends one email. The balance is paid on a new page, `/manage/payment`. If a guest cancels while a balance payment is open in another tab, the cancellation wins: the open payment is closed at Stripe first, so it can no longer be charged.

This is the fourth of five Phase 1 parts: 1a search and price, 1b booking without a card, 1c card payment, 1d cancel and pay balance, 1e booking history.

### Scope items covered

- **Scope 14**: cancel a booking at any time before check-in. Everything paid is refunded automatically and no fee is charged.
- **Scope 15**: pay the remaining balance online.
- **Scope 11, one email only**: the cancellation email, which also states the refund.

### Language we agreed on

- **Before check-in**: staff have not checked the guest in yet (`checked_in_at` is empty). Cancelling late on the check-in date still gets a full refund.
- **Cancel**: the guest cancels their own `PENDING` or `APPROVED` booking through the manage link. It is final.
- **Everything paid**: succeeded payments minus their refunds, returned newest payment first. Disputed and charged back payments are left out.
- **Remaining balance**: the total minus net paid, always paid in one go. A `CANCELLED` or `NO_SHOW` booking owes 0.
- **Refunded**: shown only once Stripe confirms the refund. Until then the page says "is being refunded".
- **Open balance payment**: the one `payments` row of a booking with kind `PAYMENT`, provider `STRIPE` and status `PENDING`. It has a PaymentIntent at Stripe that is not paid yet.

### Decisions made

#### Endpoints

Both are public, like the manage view: the token in the `X-Manage-Token` header is the access. Both need the CSRF token.

| Endpoint | What it does |
| --- | --- |
| `POST /api/v1/manage/booking/cancel` | Cancels the booking and returns the updated manage view |
| `POST /api/v1/manage/booking/payment` | Returns the client secret, the publishable key, the amount and the currency of the open balance payment, and creates it when there is none |
| `GET /api/v1/manage/booking` | Existing. Adds `branchCode`; `balanceMinor` is 0 for a `CANCELLED` or `NO_SHOW` booking. `paymentOpen` says whether a card payment is still `PENDING` (added after the review, 2026-12-26) |

#### Cancelling

- **Who and when** [Settled: scope 14, not-allowed 20, schema "Cancelling"]. Only `PENDING` or `APPROVED`, and only while `checked_in_at` is empty.
- **Cancelling wins over an open payment** [Owner, decision 3]. The order is:
  1. Read the booking from the token.
  2. If it has an open balance payment, ask Stripe to cancel its PaymentIntent. No database transaction is open during the call.
  3. In one transaction: lock the reservation, check it again, set `CANCELLED`, `cancelled_at` and `GUEST_REQUEST`, release the remaining nights, mark the closed payment `CANCELED`, create the refunds, write the audit entry and queue the email.
- **Stripe says the payment already succeeded**: the transaction records it as `SUCCEEDED` before it creates the refunds, so the refund and the email include it.
- **Stripe does not answer, or cannot close the payment**: the booking is still cancelled and the row stays `PENDING`. If the payment succeeds later, the webhook records it and refunds it. A job also asks Stripe every 5 minutes (`app.stripe.open-payment-interval`) about the open payments of `CANCELLED` and `NO_SHOW` bookings: it closes them, or records and refunds them. So a success event that never arrives keeps no money (added after the review, 2026-12-26).
- **A payment started meanwhile** [Proposed]. If the transaction finds an open payment that step 2 did not try to close, it rolls back and the steps run again.
- **Nights released** [Settled: schema "release the remaining nights"]. A guarded update, in date order, takes one from `booked_rooms` and never goes below 0. "Remaining" means from today on, in the branch timezone [Proposed].
- **Room assignment**: `room_id` and the approval values stay on the cancelled row as history [Settled: schema, `reservations`].
- **Lock order** [Proposed]: reservation, then inventory nights in date order, then payments.

#### Refunds

- One `REFUND` row for each succeeded payment, newest first, with reason `CANCELLED` and status `PENDING` [Settled: schema "Automatic refunds"]. The amount is what is left of that payment after its `PENDING` and `SUCCEEDED` refunds.
- The refund job from 1c sends them, and Stripe's answer or event finishes them. Nothing changes there.
- The existing `check_refund` trigger refuses a total above the original payment.

#### Balance payment

- **One open payment for each booking** [Owner, decision 1]. The PaymentIntent is created at Stripe first, because the schema needs its id on the row. Then the row is saved as `PENDING` with the reservation locked.
- **Reuse**: a later start reads the saved PaymentIntent and returns it. If Stripe has cancelled it, or its amount is not today's balance, the old one is closed, its row becomes `CANCELED`, and a new one is created.
- **Two starts at once** [Proposed]: the Stripe idempotency key is made from the reservation id, the number of its earlier card payments and the amount, so both calls get the same PaymentIntent. The row guarantees it after Stripe forgets the key (at least 24 hours).
- **Paid, but the event never came** (added after the review, 2026-12-26): when a start finds the open payment `succeeded` at Stripe, it records it at once and works out the balance again. Usually nothing is left, so the answer is `NOTHING_DUE`.
- **When** [Owner, decision 2]: `PENDING` or `APPROVED`, balance above 0, and `checked_out_at` empty. This includes pay-after-checkout guests who want to pay early. Full balance only.
- **A start that loses to a cancellation** closes its own PaymentIntent and answers `BOOKING_CLOSED`.
- **Metadata**: the PaymentIntent carries `reservation_id` and nothing about the guest.
- **Card only**, no wallets and no Link, as in 1c.

#### The webhook

- `payment_intent.succeeded` with a `reservation_id`: record the event, lock the reservation, then mark the row `SUCCEEDED` with `paid_at` and write `PAYMENT_RECORDED`. A row that is already `SUCCEEDED` changes nothing.
- If the booking is `CANCELLED` or `NO_SHOW` by then, everything still held is refunded in the same transaction, with reason `CANCELLED` or `NO_SHOW` [Owner, decision 3; No Show follows the same rule].
- An event with a `checkout_intent_id` works as in 1c.
- No row for the PaymentIntent answers 500, so Stripe sends it again. It should not happen: the page gets the client secret only after the row is saved.

#### Error codes

| Code | Status | When | New |
| --- | --- | --- | --- |
| `BOOKING_CLOSED` | 409 | Cancel: `CANCELLED`, `NO_SHOW` or checked in. Payment: `CANCELLED`, `NO_SHOW` or checked out | Yes |
| `NOTHING_DUE` | 409 | Start payment with a balance of 0 or less | Yes |
| `PAYMENT_UNAVAILABLE` | 503 | Stripe refused, failed or timed out at start payment | No |
| `NOT_FOUND` | 404 | Wrong, expired or missing link | No |
| `TOO_MANY_REQUESTS` | 429 | Too many wrong links, or too many payment starts, from one IP | No |

#### Email

- One new template, `BOOKING_CANCELLED`: name, reservation number, and either the refund amount or a line saying nothing was charged. It has no private link. If a card payment is still open because Stripe did not confirm that it was closed, the email says that it is refunded automatically if it went through, and never that nothing was charged (changed after the review, 2026-12-26).
- Queued once for each booking, by its dedupe key.

#### Pages

- **Payment page** [Owner, decision 4]: `/manage/payment`. The manage page puts the token in the tab's session storage and opens the page with a full page load. The token is in no address there, and Stripe's `return_url` is `/manage/payment` without it.
- **Return**: when the payment is confirmed, or the guest goes back, the token is removed from session storage and `/manage#token=...` opens with a full page load, so Stripe's script is gone before the token is in the address again.
- **Check before charging**: when the guest presses Pay, the page reads the booking again. If it is closed, it says so and does not call Stripe. After any payment error it reads the booking again too.
- **Card form**: the one from `/book/payment`, changed to take its return address and texts from the page that uses it.
- **Stored link in the queue** [Owner, decision 5]: the confirmation email's private link stays in `email_outbox.params` until the email is sent or given up, as in 1b.

### Where every value comes from

| Value | Source | Status |
| --- | --- | --- |
| Which booking | `X-Manage-Token` header, through `ManageTokenService` | Decided |
| Balance | `total_minor` minus net paid; 0 if `CANCELLED` or `NO_SHOW` | Decided |
| Refund amount | Each succeeded payment minus its `PENDING` and `SUCCEEDED` refunds | Decided |
| "Is being refunded" amount | `paidMinor` of a `CANCELLED` booking, while above 0 | Decided |
| Refund amount in the email | The sum of the refunds still on their way, older ones too (changed by Spec 09 AC-30, 2026-12-29; before: only those the cancellation created) | Decided |
| Nights to release | `reservation_nights` from today on, branch timezone | Proposed |
| Open balance payment | `payments`: `PAYMENT`, `STRIPE`, `PENDING` | Decided |
| Booking of a Stripe event | `metadata.reservation_id` of the PaymentIntent | Decided |
| Client secret | Stripe's answer. Never stored | Decided |
| Publishable key | `app.stripe.publishable-key` | Decided |
| Branch code for the `/rooms` link | `branches.code`, new `branchCode` field in the manage response | Proposed |
| Guests for the `/rooms` link | `guests` of the manage response | Decided |
| Token on `/manage/payment` | The tab's session storage | Decided |
| Payment start limit | `app.booking.start-payments-per-ip` (10) in `rate-limit-window` (15 minutes), shared with 1c | Proposed |
| Wrong link limit | `app.booking.wrong-manage-links-per-ip`, shared with the manage view | Proposed |
| Wait after paying | Every 2 seconds, up to 60 seconds, as the confirmed page | Proposed |
| Current time | The injected `Clock` | Decided |

### Acceptance criteria

#### Part 1 — Cancel (backend)

- AC-1: A valid link cancels a `PENDING` or `APPROVED` booking that is not checked in. It becomes `CANCELLED` with `GUEST_REQUEST` and the time, and the answer is the updated booking.
- AC-2: Cancelling on the check-in date, before check-in, gives a full refund.
- AC-3: A `CANCELLED`, `NO_SHOW` or checked-in booking answers 409 `BOOKING_CLOSED` and nothing changes.
- AC-4: Each remaining night gets one room back, never below 0, and can be booked again.
- AC-5: Each succeeded payment gets one `PENDING` refund row with reason `CANCELLED`, newest first, never above what is left of that payment. The existing job sends them.
- AC-6: A disputed or charged back payment is not refunded. An unpaid booking gets no refund row.
- AC-7: Two cancellations at once release the nights once and refund once.
- AC-8: The status, nights, refunds, audit entry (`RESERVATION_CANCELLED`, actor `GUEST`) and email are saved together or not at all.
- AC-9: One email gives the reservation number and the refund amount, or says nothing was charged. If a card payment is still open, it says that this payment is refunded if it went through, and not that nothing was charged. It has no private link.
- AC-10: A wrong or expired link gets the same 404 and attempt limit as the manage view, on both new calls. A call without the CSRF token is refused.

#### Part 2 — Balance payment (backend)

- AC-11: Starting a payment returns a card-only Stripe payment for the exact balance. The client cannot send an amount.
- AC-12: A reload, a second tab or two calls at once get the same Stripe payment, with one open row.
- AC-13: If Stripe has cancelled the payment or the balance has changed, the old one is closed and a new one starts.
- AC-14: A fully paid booking answers 409 `NOTHING_DUE`. A `CANCELLED`, `NO_SHOW` or checked-out booking answers 409 `BOOKING_CLOSED`.
- AC-15: An open payment never counts as paid: not in the balance, the payment status or the unpaid booking limit.
- AC-16: Stripe's success event marks the row `SUCCEEDED` once, with an audit entry, also when it is repeated. The booking then shows Paid and a balance of 0.
- AC-17: If Stripe is down, starting a payment answers 503 and saves nothing. The 11th start from one IP in 15 minutes answers 429.
- AC-18: Cancelling closes the open payment at Stripe first and marks it `CANCELED`. Paying it afterwards fails with no charge.
- AC-19: If it was already charged, it is recorded and refunded with the rest, and the email includes it.
- AC-20: If Stripe does not answer, the booking is still cancelled. A payment that succeeds later is recorded and refunded.
- AC-21: A payment start that loses to a cancellation closes its own Stripe payment and answers `BOOKING_CLOSED`.
- AC-22: A payment that succeeds on a `NO_SHOW` booking is refunded with reason `NO_SHOW`.
- AC-23: No token, client secret or card data appears in a log or a stored event.

#### Part 3 — Manage page (frontend)

- AC-24: The Cancel dialog uses the S04 text. Its link opens `/rooms` with the branch and guests filled in.
- AC-25: "Cancel booking" sends one request for a double click, then shows Cancelled, a balance of 0 and "₱X is being refunded" if something was paid.
- AC-26: A failed cancellation shows a message and keeps the booking on screen. `BOOKING_CLOSED` reloads the booking; a 404 shows the wrong-link state.

#### Part 4 — `/manage/payment` (frontend)

- AC-27: "Pay remaining balance" opens `/manage/payment`. The token is in no address there, or in Stripe's return address.
- AC-28: Before charging, the page checks the booking again. If it was cancelled, it shows "This booking was already cancelled" and does not charge. "You were not charged" appears only when that is certain.
- AC-29: After paying, the page checks every 2 seconds for up to 60 seconds, then returns to the booking. If it is not confirmed by then, it offers Try again.
- AC-30: A declined card, 3-D Secure, a reload and Stripe being down behave as on `/book/payment`.
- AC-31: `/manage/payment` without a stored token shows the wrong-link state. The token is removed when the guest finishes or goes back, and otherwise when the tab closes.
- AC-32: Every new text of Parts 3 and 4 exists in each locale folder under `frontend/messages/` (English only today), and no color is hard-coded.

### Assumptions

- There is no email for a balance payment, and none for a late refund. Emails and pages stay in English, as in 1b and 1c; translations come in Phase 5.
- A booking whose check-in date has passed can still be cancelled until Phase 2 adds the no-show and expired-Pending jobs. The refund is the same: the full amount paid.
- Staff check-in and check-out arrive in Phase 2. Until then the balance can also be paid after the check-out date.
- Cancelling can take up to about a minute when a payment is open and Stripe does not answer (5 seconds to connect, 15 to read, 2 repeats).
- A refund that fails still shows "is being refunded". Only the log reports it until Phase 2 adds the staff notice.
- An open payment the guest leaves unpaid stays `PENDING` until the booking is paid or cancelled. If Stripe could not be reached during a cancellation, its row stays `PENDING` until the job reaches Stripe. It counts for nothing until then.

### Owner decisions

All made on 2026-12-25.

1. **One open balance payment for each booking**, saved as a `PENDING` row and reused. Reason: Stripe's idempotency key can expire after 24 hours, and an old tab could then pay twice.
2. **Payable online until check-out**, full balance only. S08 wins over S04, which shows the button only before check-in. After check-out the guest pays at the hotel (scope 28).
3. **Cancelling wins.** The open payment is closed at Stripe before the booking is cancelled, and the other tab says the booking was already cancelled. The automatic refund stays only for a charge that already went through, or when Stripe does not answer.
4. **A separate payment page.** Reason: anyone with the private link can cancel the booking, and Stripe's documentation does not say whether its script collects the page address.
5. **The private link may stay in `email_outbox.params`** until the email is sent or given up. Closes the question left open by Spec 02 AC-35.

### Open decisions

None block the build.

### Not in 1d

- Booking history: 1e (Scope 13).
- Cancelling by staff, and refunds of cash, transfers and external card payments: Phase 2 (Scope 26, 28).
- Charges added during the stay, which will be part of the balance: Phase 2.
- The reasons on disabled buttons for a guest who is checked in or out: Phase 2, with check-in. The server already refuses.
- The no-show and expired-Pending jobs: Phase 2.
- Staff notices, including the one for a failed refund: Phase 2.
- Invoice and receipt PDF (Scope 16), change history and review on the manage page.
- Paying part of the balance.
- Any change to `hotel_schema_v4.1.md` or a new migration. 1d needs none.

### How to build it

Each part is one branch. Merge in this order.

#### Part 1 — Cancel (backend, `feature/1d-part-1-cancel`)

1. `availability/repositories/InventoryRepository.java`: a guarded update that releases one night. `availability/AvailabilityService.java`: `releaseNights`, in date order, beside `claimNights`.
2. `payments/PaymentService.java`: refund everything still held of a reservation, newest payment first, and return the sum. It must also leave a `MANUAL` payment's refund as `PENDING`.
3. `reservations/repositories/ReservationRepository.java`: a locked read. `reservations/ReservationService.java`: the cancellation transaction, usable by staff cancellation later.
4. `reservations/ManageBookingService.java` and `ManageBookingController.java`: `POST /cancel`, sharing the token and wrong-link checks of the view. `ManageBookingResponse.java` and `ManageBookingMapper.java`: `branchCode`, and the balance of a closed booking.
5. `security/SecurityConfig.java`: add the path to the public POST list. `exceptions/ErrorCode.java`: `BOOKING_CLOSED`.
6. `notifications/EmailTemplate.java`, `templates/email/booking-cancelled.html`, `i18n/email.properties`: the email.
7. Tests: AC-1 to AC-10 in a new `CancelBookingTests`. Closes TC-014-01, -02, -03 and -05, and the Stripe part of TC-014-04. Extend `ManageBookingTests` for the new field and TC-012-05.

#### Part 2 — Balance payment (backend, `feature/1d-part-2-balance-payment`)

1. `payments/StripeGateway.java` and `StripeClientGateway.java`: create a PaymentIntent for a reservation, and cancel one. Read the amount too.
2. `payments/PaymentService.java`: find, save, close and complete the open balance payment.
3. `reservations/ManageBookingService.java` and `ManageBookingController.java`: `POST /payment`, with the 1c start limit. `SecurityConfig.java` and `ErrorCode.java`: the path and `NOTHING_DUE`.
4. The cancellation closes the open payment first, as in "Cancelling".
5. `payments/StripeWebhookService.java`: the `reservation_id` path.
6. Tests: AC-10 to AC-23 in a new `BalancePaymentTests`, and new cases in `StripeWebhookTests` and `StripeClientGatewayTests`. Closes TC-015-01.

#### Part 3 — Manage page (frontend, `feature/1d-part-3-cancel-dialog`)

1. Read the Next 16 guides in `frontend/node_modules/next/dist/docs/` first, as `frontend/AGENTS.md` says.
2. `features/booking/manage-api.ts`: `branchCode` and the cancel call.
3. `features/booking/manage-client.tsx`: the real dialog. `manage-view.tsx`: the updated booking, the refund line, and the wrong-link state after an action. A refresh that fails for another reason keeps the booking on screen.
4. `messages/*/booking.json`: the new texts.
5. `e2e/manage-pages.spec.ts`: AC-24 to AC-26. Replaces the "not available yet" case of TC-012-09.

#### Part 4 — `/manage/payment` (frontend, `feature/1d-part-4-manage-payment`)

1. `features/booking/payment-form.tsx`: let the card form be used by both payment pages.
2. `app/manage/payment/page.tsx` and its view in `features/booking/`: session storage, the start-payment call, the check before charging, the wait and the return.
3. `manage-view.tsx`: "Pay remaining balance" opens the page. `messages/*/booking.json`: the new texts.
4. A new mocked `e2e/manage-payment-pages.spec.ts`: AC-27 to AC-32. Extend `card-booking-flow.spec.ts` with a paid balance and a cancellation, run by hand with real Stripe test cards and `stripe listen --latest`.

#### After the last part

Run `/check verify` and `/check review`, then `/docs-sync` for `context/test-cases.md`, the tracker, `CLAUDE.md`, S04 page 7 (when the balance can be paid, the payment page) and Spec 02 AC-41 and AC-51. Because 1d refunds money, a fresh session should read this spec for gaps before the build starts.

### Conflicts found between the documents and the code

- S04 page 7 shows "Pay remaining balance" only before check-in; S08 allows it during the stay. Settled by decision 2.
- `ManageBookingMapper` calculates the balance as total minus paid for every status, so a cancelled unpaid booking would show the full total as owed. Part 1 changes it to 0.
- `PaymentService.refundInFull` refunds one whole payment and does not look at earlier refunds. The cancellation needs its own method.

### Could not verify

Check each point before the part that uses it.

- No test, build or app run was made for this spec. Every statement about the code comes from reading it.
- Which PaymentIntent states Stripe lets the app cancel, `processing` in particular. A payment that cannot be closed follows AC-20.
- What `confirmPayment` returns in the browser for a PaymentIntent cancelled during a 3-D Secure check.
- Whether Stripe's script collects the page address. The separate page makes the answer unimportant.
