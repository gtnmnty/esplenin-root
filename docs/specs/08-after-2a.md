# Spec 08 — Changes after Phase 2a

Status: Implemented
Date: 2026-12-27
Decided by: owner, 2026-12-27, after the real Stripe run of Phase 2a

Number 07 is kept for Phase 2b Stay.

## Decisions

1. **A refund the card cannot take is returned by cash or bank transfer, and staff record it.** Brought forward from 2c (Spec 06, "Decided for 2c"). Reason: with real Stripe, a refund that Stripe reported as failed was refused at every repeat.
2. **Opening the booking history needs a 6 digit code, sent by email. Asking for a link ends nothing.** Every other link and session of the address ends when a link is opened with its code. Reason: until now anyone who knew an address could end its link. A code alone would not stop that, because the request ended the link. Replaces that part of Spec 05.
3. **A payment without a booking:** the guest is told on the page and by email that the booking no longer exists and that the money is on its way back. Staff are told too.
4. **Rooms of a theme that is switched off are hidden and cannot be booked, at once.** Bookings that exist stay valid.
5. **Stripe outages:** a circuit breaker, and a limit on calls at the same time.
6. **Sign-in, sign-out and switching accounts are told to every tab** (`BroadcastChannel`).
7. **Every character counts as one,** as the database counts it. An emoji made of several characters, such as a family, still counts as several.
8. **Each environment has its own Stripe account.** A hard rule, no code. Reason: two environments on one account refund each other's payments.
9. **Room blocks** (Scope 42, built with its screen): Supervisor or higher, up to 1 year ahead (a setting). Refused when an approved booking holds the room, or when a night would be oversold. For nights past the inventory window, the inventory job counts the block when it adds the night.

## Contract

### Refund by cash or transfer

- `POST /api/v1/staff/reservations/{id}/refunds/{refundId}/manual`, body `{"method": "CASH" | "BANK_TRANSFER", "reference": string | null}`. It answers like `/repeat`. The amount is the failed refund's own.
- Every refund in the details gets `method` (`CARD`, `CASH`, `BANK_TRANSFER`) and `canRecord` (boolean), beside `canRepeat`, plus `recordedBy` (the employee's name) and `reference`, both null for a card refund.
- Stored as a `REFUND` row: provider `MANUAL`, that method, `SUCCEEDED`, the employee in `recorded_by_id`, the reason of the failed refund, `idempotency_key` = the failed row's id.
- Staff see "Cash refund" or "Bank transfer refund" as its status.

### History with a code

- `POST /api/v1/history/link`: as before, but revokes nothing.
- `POST /api/v1/history/code`, header `X-History-Token`: emails a code to the link's address. 202, no body. 404 for a dead link, 429 with `Retry-After`.
- `POST /api/v1/history/session`, header `X-History-Token`, body `{"code": "123456"}`: answers `{"token", "expiresAt"}`. 400 `CODE_INVALID` or `CODE_EXPIRED`, as for the booking code.
- `GET /api/v1/history/bookings`: header `X-History-Session` in place of `X-History-Token`.
- The manage endpoints take that same session, with `X-Booking-Number`, unchanged. One session serves the list and every booking opened from it.

### Lost payment

- `GET /api/v1/checkout-intents/{id}` gets a fourth status, `PAYMENT_REFUNDED`, also when the intent row is gone. A completed intent stays `COMPLETED`.

### Notices

- A notice gets `targetUrl` (string or null): `?booking=<reservation id>` for a booking, the payment's page at `https://dashboard.stripe.com/` for a payment without a booking (Super Admin only), else null.

## Acceptance criteria

### Refund by cash or transfer (backend)

- AC-1: "Refund again" is offered and accepted only while no refund of that payment has failed at Stripe itself (a failed row with a Stripe refund id). Otherwise 409 `REFUND_NOT_REPEATABLE`.
- AC-2: A failed card refund can be recorded as returned by cash or bank transfer: Receptionist or higher, own branch, Super Admin any branch. A transfer needs a reference (1 to 100 characters), cash takes none.
- AC-3: Each failed refund is settled once, by a repeat or by a record. Two requests at the same moment save one row, and the other gets 409. The refunds of a payment never exceed it.
- AC-4 (goodwill part replaced by Spec 13 AC-10): A refund that has not failed, a goodwill refund, and one whose payment is disputed or charged back get 409. A failed refund without a Stripe id is looked up at Stripe first. One that is on its way or done there is saved as such, and the request gets 409. One that failed there is saved as failed, and the record goes on. A late event never brings back a failed refund when the refunds of the payment would then exceed it.
- AC-33: Before a record or a repeat the server asks Stripe what it has returned of that payment, whoever started it. 409 `PAYMENT_DISPUTED` when the payment is disputed there. When Stripe has returned more than the app knows: 409 `PARTLY_REFUNDED` if that is less than the failed refund, else 409 `ALREADY_REFUNDED`. When Stripe does not answer, nothing is saved (503). "Refund again" stays offered for a disputed payment, because it works once the hotel has won the dispute.
- AC-5: `REFUND_RECORDED` is audited with the employee, the method and the amount, never the reference. The booking's payment status counts the recorded refund like any other.
- AC-6: Migration `V3` relaxes `check_refund` for this case only: the payment is a succeeded card payment with a failed card refund, and the new row is cash or bank transfer. Every other mismatch is still refused by the database.

### History with a code (backend)

- AC-7: Asking for a link changes no other link or session. Migration `V4` allows several live links per address, a `HISTORY_CODE` purpose, and indexes the live tokens by email.
- AC-8: A code has the length, life, guesses and request limits of the booking code. It opens only the link it was sent for. A new code ends the earlier one. All limits are per link, so whoever holds an old link cannot block a new one. All wrong guesses of a link are added up, also over new codes: at 15 (a setting) the link is dead.
- AC-9: A right code starts one session of 30 minutes and ends every other link and session of the address, in one transaction. The used link stays live until its own end. Of two calls with one code, one passes.
- AC-10: Without a session no booking data leaves the API. A link token alone gets 404 on the list. Wrong links and sessions still share the 10 attempts per IP.
- AC-11: No code or token appears in a log, an audit entry or an error.

### Themes (backend)

- AC-12: Room types of an inactive theme are absent from search, `listAll`, details and quotes (404 for one by id), and no booking can be started or completed on them. A payment that arrives after the theme was switched off follows the room-gone path.
- AC-13: Existing bookings, the manage page, history and staff pages still show the names. The inventory still counts the rooms.

### Lost payment and outages (backend)

- AC-14: A payment without a booking is refunded as before. When its checkout intent still exists, the guest gets one email in their language, and the branch's staff and the Super Admins get the notice once.
- AC-15: The cleanup never deletes an unfinished intent whose payment can still succeed: it closes the payment at Stripe first. One that has already succeeded is handled as its event would be. When Stripe does not answer, the intent waits for the next run. A payment of which money was already returned, or that is disputed, is never booked. If a part was returned, the rest is refunded, and guest and staff are told that amount. If all of it was returned, nothing more happens. A disputed one cannot be refunded, so the log has an error for a person to check. An event older than one minute, and every payment the cleanup finds, is checked at Stripe for this first. A payment Stripe does not know counts as closed, and after 7 days (a setting) the intent is deleted in any case, so guest data does not stay for ever.
- AC-16: The status is `PAYMENT_REFUNDED` once the refund of such a payment was accepted.
- AC-17: After repeated failures of Stripe (outage, timeout, rate limit) calls fail at once for a while, then a few are tried. A refused card, refund or request never counts as a failure. Callers get today's 503.
- AC-18: At most a set number of Stripe calls run at once. A call over the limit fails at once with the same 503.
- AC-19: The overdue job works on a few bookings at once (a setting, 4). With Stripe silent, every overdue booking without an open card payment is closed in that run. One with an open card payment is closed too when its turn comes, and its payment is settled later (Spec 06 AC-27); those not started within the minute wait for the next run. Invariants 1 and 2 hold, and each booking is closed once.

### Texts and notices (backend)

- AC-20: Text limits of requests count characters as the database does, with one shared constraint. Passwords and tokens keep their own rules.
- AC-21: `targetUrl` as in the contract. The Stripe link follows the mode of the key and holds no secret.

### Staff pages (frontend)

- AC-22: When a sign-in, sign-out or account switch completes, every other tab hears `AUTH_CHANGED` with the new employee's id, or null. A tab that shows another employee drops all data and running requests at once, sends nothing more for the former employee, and opens the page the new session allows. The same employee changes nothing.
- AC-23: The result of an action, good or bad, shows at once in a pop-up message that stays through a change of branch or section, names the booking, is announced once, and can be closed.
- AC-24: No cell covers another at 320, 375, 768 and 1440 pixels, in every table with an action column.
- AC-25: A notice with a `targetUrl` is a link. One within the app opens the booking and can be opened in a new tab. Only `?booking=` of the app and `https://dashboard.stripe.com/` are followed.
- AC-26: A failed refund shows "Refund again" or "Record refund" as the API says, never one the app knows cannot work. A dispute or a refund made at Stripe is learned only when the button is pressed, and the refusal then says so. The dialog asks for cash or bank transfer, and the reference of a transfer, and says that the money must have been returned first.
- AC-27: Forms count characters as AC-20 does. zod's `max` already does; the desk dialogs and the search text did not.
- AC-28: The Cancel dialog shows the amount held now, also when the guest pays while it is open.

- AC-31: A desk page the browser restores shows no guest data before the session is confirmed.
- AC-32: At 400% zoom every control of the details and dialogs can be reached. The details scroll by keyboard in every browser. Focus is visible in forced colors, and is never lost after "Mark as read" or a page change. Search results are announced once.

### Guest pages (frontend)

- AC-29: A page opened with a history link offers "Send me a code", then asks for it. Nothing is sent before the guest presses it, so mail scanners send no codes. It has resend and its wait, wrong and expired codes, and a dead link. The list and `/manage` use the session. When it ends, the page asks for a new code. No token or code is in a URL sent to a server, or in the browser's storage beyond today's.
- AC-30: The page after payment says that the booking no longer exists and the money is on its way back, for `PAYMENT_REFUNDED`. For a checkout nobody knows, it says that a payment would be returned.

## Accepted limits

- A new code entered on `/manage`, or in another tab, ends the earlier session. Back to the list then asks for one more code.
- The payment page and the pages after it cannot ask for a new code, because the 30 day link is not kept in the browser's storage. The guest opens the link in the email again.
- A payment refunded at Stripe by hand less than a minute after it was made can still be booked, because Stripe is not asked about such a fresh event.
- A payment that someone partly refunded in the Stripe Dashboard cannot be settled in the app: a Super Admin returns the rest there, and the app keeps showing its own refund as failed.
- A card disputed before its payment event is handled is not booked. The page after payment stays on "Confirming", and only the log tells of it, until the dispute events of Phase 3.
- While Stripe is silent and the breaker has not opened yet, a payment start can take longer than the 30 seconds the page waits.
- A tab that showed the desk and then went Back to a guest page loads that page again when another employee signs in.
- Whoever holds a history link can have 3 codes sent to its address every 15 minutes, until the link ends.

## Out of scope

- An email to the guest about a refund returned by hand, undoing a record made by mistake, and a notice when Stripe reports a refund that was also returned by hand (2c).
- A notice about a disputed payment without a booking (Phase 3, with the dispute events).
- A status "on its way" for transfers: staff record the refund once it is done.
- The room block screen (decision 9) and theme management (Scope 58).

## Parts

Backend first, each in its own branch from `main`:

1. `feature/28-manual-refund`: AC-1 to AC-6, AC-20, AC-21, AC-33.
2. `feature/9-lost-payments`: AC-14 to AC-19.
3. `feature/13-history-code`: AC-7 to AC-13.
4. Frontend `feature/28-desk-follow-ups`: AC-22 to AC-28, AC-31, AC-32.
5. Frontend `feature/13-history-code`: AC-29, AC-30.

Parts 3 and 5 are released together: the old page cannot open the new history.

## Schema

The approved texts for `V3` and `V4` are in `hotel_schema_v4.1.md` (2026-12-28), listed there under "Changes after v4.1, as migrations".
