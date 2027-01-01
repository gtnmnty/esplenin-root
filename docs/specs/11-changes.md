# Spec 11 — Changes (Phase 2e)

Status: Implemented
Scope items: 24 (early checkout was built in 2b), 25, 41; a new "booking changed" email under 11; 63, correct the guest email of a staff booking
Date: 2026-12-30

This is the last of five Phase 2 parts: 2a queue and rooms, 2b stay, 2c desk money, 2d staff bookings, 2e changes.

## What we are building

Staff change a booking after it is made. Before check-in they reschedule a late arrival or modify the dates or the guest count. After check-in they extend the stay. A Receptionist gets 2 date changes for each booking; a Supervisor or higher passes that count with a reason. A Supervisor or higher can also correct the email of a booking that staff entered. Every change reprices the stay on the server, settles the money, is audited, and sends the guest an email.

Five parts, each on its own branch: three backend, then two frontend (see "How to build it"). No migration.

The rules of schema section 7, "Changing a booking" and "Rescheduling a late arrival", apply. This spec settles what they leave open.

## Language we agreed on

- **Reschedule**: staff move the check-in date to a later date before check-in, for a late arrival. The check-out date is optional; left empty, the number of nights stays the same. A reason is required. Audit action `RESERVATION_RESCHEDULED`, refund reason `BOOKING_RESCHEDULED`.
- **Modify**: any other date change before check-in (an earlier check-in, a longer or shorter stay), or a change of guest count. Below the limit only a later check-in date needs a reason (decision 8). Audit action `RESERVATION_MODIFIED`, refund reason `BOOKING_MODIFIED`.
- **Extend**: a later check-out date for a guest who has checked in. Nothing else can change in house.
- **Date change**: one reschedule or one modify that changes a date before check-in. Each adds 1 to `date_change_count`. A change of guest count only, an extension and an early checkout do not count (Spec 06).
- **Supervisor override**: after 2 date changes a Receptionist is refused. A Supervisor or higher makes the change themselves, with a required reason, and the audit entry holds `override: true`. There is no approval request.

## Decisions made

All by the owner on 2026-12-30, in the `/architect` session.

1. **Booked taxes.** A changed stay keeps the tax lines it was booked with (method, rate, inclusive), applied again to the new nights and the new guest count. No tax rule is added and none is dropped, even when the new dates fall under a rule that did not exist at booking. Nights that stay keep their rate, and added nights use today's `room_types.price_minor` (schema). Reason: an old booking does not change when a rule changes, early checkout already works this way (Spec 07 AC-18), and a tax line holds one rate for each rule. Cost: a stay moved into a period with a new or higher tax pays the old one.
2. **Same limits for every role.** The new check-in is today or later in the branch and within the branch's maximum advance from today, and the stay is within the maximum stay. Extend checks only the maximum stay, counted from the original check-in date. The Supervisor override passes the count of 2 only. Reason: the limits are branch rules about the stay, and a change that skips them is a way around the booking form. Cost: a guest in house for the maximum stay must check out and book again.
3. **An overdue guest can be extended.** Extend starts at the current check-out date, so the added nights include the ones already stayed. They are charged and claimed in the inventory like any added night. The new check-out date is today or later. Reason: otherwise the only way to charge an overstay is a hand-typed charge, with no inventory and no tax lines. Cost: when a past night was sold out on paper, it cannot be charged as a night.
4. **The guest gets an email** (`BOOKING_CHANGED`) after every reschedule, modify and extension. Reason: a change can raise the price, and an email catches a change made on the wrong booking. Scope 11 gains the email.
5. **Correcting the email is in 2e**, as a fifth action. This settles two open questions of Spec 10:
   - Who: a Supervisor or higher, with a required reason.
   - Which bookings: only those entered by staff (`WALK_IN`, `PHONE`), while Pending or Approved and not checked out. An online guest typed their own address.
   - Links: every live manage link of the booking ends at once, waiting emails of the booking are cancelled, and a new booking link goes to the new address.
   - The old address gets one short email with the reservation number, no link and no new address.
   - The new address gets the check a new staff booking makes on its email: no open balance.
   - The audit entry holds the reason and both addresses masked (`j***@example.com`). This is an exception to the rule that the audit holds no guest data, so that a misuse can be looked into.
   - Email only. Name, phone and country cannot be changed.
   - Cancelling a booking does not end its links, as today: the guest follows the refund with them, and the page shows no name, email or phone.
   - There is no limit on the number of corrections; each is audited.

Decided by the owner on 2026-12-30 as well, after the five parts were merged:

6. **A room lost after the preview.** A reschedule or a Modify is refused when the booking would lose its room and the preview did not say so. The dialog shows the preview again, with the warning; saving then releases the room. When the warning was seen, or the room is free again, the save goes through. Reason: staff may not take a room from a guest without knowing it.
7. **Two desks at the same moment.** The request says which dates and guests staff saw, or which email address, and it is refused when the booking no longer has them. Only these fields are compared. An extension does not send them: the dialog reads the booking again before it saves. Reason: the slower desk would undo a change it never saw.
8. **A Modify to a later check-in date needs a reason**, like a Reschedule. Reason: the log must say why a guest arrives later, whichever button was used.
9. **A bill that grows keeps the money that waits at the desk.** When a longer stay or an extra charge leaves money owed, refunds that staff still have to return by hand are cancelled, newest first and only as far as needed; the rest of the last one waits as a new refund. Card refunds are on their way already and are not cancelled. A booking with money due is never shown as Paid. Reason: the guest would get money back and pay it again. Example: Ana paid 3 nights in cash, leaves a night earlier, and 1 night waits to be returned. She takes the night back: nothing is returned and nothing is owed.
10. **A failed card refund is limited before check-out too.** It is recorded by hand or sent again only as far as the hotel holds more than the bill (Spec 09 AC-29 had this after check-out). A cancelled booking or a no-show has no bill, so all of it goes back. Reason: a longer stay may have used the money since.
11. **The booked tax on an added night.** When a nightly tax rule has ended and a rule with the same code replaced it, an added night pays the amount of the booking. When nothing replaced it, the night pays no such tax. Reason: decision 1. Before going live, an accountant must confirm that the booked amount may be charged after a raise.
12. **A corrected refund pays what the guest owes first.** When a record of a returned desk refund is corrected and the guest owes money, that money pays the bill, as in decision 9. Only the rest waits to be returned (owner, 2026-12-31). Reason: the money never left the desk, so the desk would owe and be owed the same amount, and a guest who must pay in full could not check out. Example: a night that Ana paid in cash was marked as returned by mistake, and she then owes 1 night. A Supervisor corrects the record: nothing is owed and nothing waits.
13. **A card that Stripe failed to refund is not tried again.** Once Stripe itself has failed a refund of a card payment, no later automatic refund goes to that card: the desk returns the money by cash or bank transfer and records it (owner, 2026-12-31). A refund that Stripe refused to create is still tried again, as for "Refund again". Reason: Spec 08 decision 1 says the same for the button, and a second try to a closed card only makes the guest wait. Example: Ana paid 3 nights by card and cuts the stay to 1 night, and the refund of 2 nights fails at Stripe. She takes a night back: the desk returns 1 night, and nothing more is sent to the card.

A check-in that is undone after an extension keeps the longer stay, and this does not count as a date change.

## Where every value comes from

| Value | Source | Status |
| --- | --- | --- |
| Rate of a kept night | `reservation_nights` | Decided |
| Rate of an added night | `room_types.price_minor` when the change is saved | Decided |
| Taxes of the changed stay | The booking's `reservation_tax_lines`; for a nightly tax, the dates of its `tax_rules` row, and for an added night also those of a rule with the same code | Decided |
| New subtotal, tax, total, price difference | Computed by the server | Decided |
| Refund or new balance | `PaymentService.refundAbove` and `heldAbove`, `ReservationService.balanceMinor` | Decided |
| Refund reason | `BOOKING_RESCHEDULED` for a reschedule, else `BOOKING_MODIFIED` | Decided |
| Maximum advance, maximum stay | Branch settings (`BranchSettings`) | Decided |
| Guest limit | `room_types.max_guests` | Decided |
| Receptionist limit of 2 | A new `app.booking` setting, default 2 (S08) | Decided |
| Date changes used | `reservations.date_change_count` | Decided |
| "Today" | The injected `Clock`, in the branch timezone | Decided |
| No-show cutoff | End of the new check-in date, branch timezone | Decided |
| Manage link expiry | `ManageTokenService.moveExpiry` with the new check-out date | Decided |
| Whether the room is kept | A query: no other reservation and no block on the room for the new dates, and the room is usable | Decided |
| Reason, new dates, guests, new email | Typed by staff, validated on the server | Decided |
| Email language | `reservations.guest_locale` | Decided |
| Masked addresses in the audit | Computed from the old and the new email | Decided |
| S02 numbers of the two new scope items | 11 (the email) and 63 (correct the email), owner, 2026-12-31 | Decided |

## Acceptance criteria

All endpoints are under `/api/v1/staff/reservations`.

### Part 1, reschedule and modify (backend)

- AC-1: `GET /{id}/change` with proposed dates and guests returns the new total, the price difference, the refund to the card, the refund at the desk or the new balance, whether the room is kept, and the date changes used and allowed. It writes nothing.
- AC-2: After a change, kept nights have their stored rate, added nights today's price, and the tax lines are the booked ones applied to the new nights and guests. `required_payment_minor` does not change. An approved room-type change gives the nights from tonight on a new rate (Spec 13 AC-22).
- AC-3: `POST /{id}/reschedule` takes a check-in date later than the current one, an optional check-out date (empty keeps the number of nights) and a reason of 1 to 255 characters. An earlier or equal check-in date, or no reason, is 400.
- AC-4: `POST /{id}/modify` takes check-in date, check-out date and guests. A request that changes nothing is 400 `NOTHING_CHANGED`. More guests than the room type sleeps is 400 `TOO_MANY_GUESTS`.
- AC-5: Both work only while the booking is Pending or Approved and not checked in; otherwise 409 `BOOKING_CHANGED`. The new dates follow the stay rules for every role: `STAY_DATES_INVALID`, `CHECK_IN_PAST`, `CHECK_IN_TOO_FAR`, `STAY_TOO_LONG`.
- AC-6: In one transaction only the added nights are claimed and only the removed nights released, in date order. A full added night is 409 `ROOM_UNAVAILABLE` and nothing changes. When two changes want the last room of a night, one succeeds.
- AC-7: A date change adds 1 to `date_change_count`; a change of guest count alone adds nothing. A Receptionist at the limit gets 403 `DATE_CHANGE_LIMIT`. A Supervisor or higher at the limit needs a reason (400 without), and the audit entry holds `override: true`.
- AC-8: An Approved booking whose room is free on the new dates keeps it, and `no_show_cutoff_at` is the end of the new check-in date. If the room is taken, blocked or not usable, `room_id`, `approved_at`, `approved_by_id` and `no_show_cutoff_at` are cleared, the status is Pending, and the branch gets a `BOOKING_CHANGED` notice. A Pending booking stays Pending.
- AC-9: Money above the new bill is refunded automatically, newest payment first: card refunds go to Stripe, desk refunds wait to be recorded, with their notice. Money that is missing becomes the balance, shown and payable on `/manage`. An open Stripe payment is closed first.
- AC-10: The request carries the amounts staff saw. Different amounts are 409 `AMOUNTS_CHANGED`, checked before Stripe is called and again under the lock.
- AC-11: Each change writes one audit entry, `RESERVATION_RESCHEDULED` or `RESERVATION_MODIFIED`: the old and new dates, guests and total, the price difference, the reason and `override`. No guest data.
- AC-12: The manage link's expiry follows the new check-out date. `/manage` shows the new dates, guests and total.
- AC-13: The guest gets one `BOOKING_CHANGED` email for each change, also for a change back to earlier dates, in the guest's language: old and new dates, guests, new total, the difference, and that the room is confirmed again when the booking went back to Pending. It holds no link.
- AC-14: Only a Receptionist or higher of the booking's branch; another branch is 404; no staff session is 401. No guest endpoint changes dates or guests.
- AC-15: `StaffReservationDetails` adds the date changes used, the limit and the room type's guest limit.

### Part 2, extend (backend)

- AC-16: `POST /{id}/extend` works only for a guest who is checked in and not checked out. The new check-out date is after the current one and today or later. The whole stay is within the maximum stay, else `STAY_TOO_LONG`.
- AC-17: Added nights, past ones too, are claimed and cost today's price with the booked taxes. A full night is 409 `ROOM_UNAVAILABLE`. Another reservation or a block on the room on an added night is 409 `ROOM_TAKEN`. Nothing changes on a refusal.
- AC-18: An extension needs no reason, does not change `date_change_count`, writes `RESERVATION_MODIFIED`, raises the balance, moves the manage link's expiry and sends the `BOOKING_CHANGED` email. An overdue guest extended to a later date is no longer overdue.
- AC-19: The preview of AC-1 and the check of AC-10 work for an extension.

### Part 3, correct the email (backend)

- AC-20: `POST /{id}/guest-email` takes an email and a reason of 1 to 255 characters. Supervisor or higher; a Receptionist gets 403; another branch is 404.
- AC-21: Only for a booking with source `WALK_IN` or `PHONE` that is Pending or Approved and not checked out; otherwise 409. The same address is 400. An address with an open balance is refused as for a new staff booking.
- AC-22: Every live manage link of the booking stops working at once. Waiting emails of the booking are cancelled. A new booking link goes to the new address.
- AC-23: The old address gets one email with the reservation number, no link and no new address.
- AC-24: The audit entry `GUEST_EMAIL_CHANGED` holds the reason and both addresses masked. The booking shows in the history of the new address and no longer in the history of the old one, also for a history session that is already open.

### Part 4, Reschedule and Modify dialogs (frontend)

- AC-25: "Reschedule" and "Modify" open real dialogs for Pending and Approved bookings before check-in. Reschedule has check-in date, optional check-out date and reason. Modify has both dates and guests.
- AC-26: Before confirming, staff see the new total, the difference, the refund or the new balance, and a warning when the room will be released.
- AC-27: The dialog shows "Date changes used: n of 2", with both numbers from the server. At the limit a Receptionist sees the dates disabled with "Ask a Supervisor" and can still change the number of guests (owner, 2026-12-30); a Supervisor or higher sees a required reason.
- AC-28: Every refusal of Part 1 shows its own text. After success the desk lists and the booking panel show the new state.

### Part 5, Extend stay and Correct email (frontend)

- AC-29: "Extend stay" is offered for a guest in house, with the preview of AC-26, and shows the refusals of Part 2.
- AC-30: "Correct email" is offered only to a Supervisor or higher and only on an open staff booking. It has the address and a required reason.
- AC-31: All new texts are in `messages/en/staff.json`. No color is hard-coded. `pnpm lint` and `pnpm build` pass. The mocked `desk-*` specs cover AC-25 to AC-30.

### After the merge (decisions 6 to 13)

- AC-33: `POST /{id}/reschedule` and `/{id}/modify` take `seen`: the old check-in date, check-out date and number of guests, and `roomReleased` of the preview. A missing one is 400. Another stay than the booking has is 409 `BOOKING_CHANGED`, and nothing changes. Of two desks that save at the same moment, one succeeds.
- AC-34: A change that releases the room while `seen.roomReleased` is false is 409 `ROOM_TAKEN`, and nothing changes. The dialog then shows the preview again with the warning, and saving works.
- AC-35: `POST /{id}/guest-email` takes `currentEmail`, the address staff saw. Another one than the booking has is 409 `BOOKING_CHANGED`, and nothing changes.
- AC-36: A Modify to a later check-in date without a reason is 400 `VALIDATION_FAILED`. Any other Modify below the limit needs none. The dialog says so before it sends.
- AC-37: When a change, an extension or a charge leaves a balance, waiting desk refunds of the booking become `CANCELED`, newest first and only as far as the balance needs. The rest waits as a new refund. Each one is audited as `REFUND_CANCELED`. The preview shows the balance after this, and the dialog says not to return waiting money before the change is saved. Card refunds stay as they are.
- AC-38: While a balance is due, the payment status is never `PAID` on the desk pages and on `/manage`. Without a finished refund it is `PARTIALLY_PAID`. A closed booking owes nothing, so its status does not change.
- AC-39: On an open booking a failed card refund is recorded only for what the hotel holds above the bill, and "Refund again" is offered only when that is all of it. When nothing is above the bill, both are refused with 409 `REFUND_NOT_REPEATABLE`. On a cancelled booking or a no-show all of it can be returned.
- AC-40: An added night outside the dates of the booked nightly tax rule pays the booked amount when a rule with the same code of the same branch covers the night, and nothing otherwise. A stay booked across a raise has a line for each rule; such a night pays one of them, the latest. The night keeps this tax when the stay is changed again.
- AC-41: When a refund record is corrected and the booking has a balance, waiting desk refunds, the corrected one included, become `CANCELED` as in AC-37, and the rest waits. The answer shows the balance after this. The correction is audited as `REFUND_CORRECTED` and each canceled refund as `REFUND_CANCELED`. The debt of a guest who has checked out is settled once nothing is owed. With no balance, and for a cancelled or no-show booking, the whole refund waits again.
- AC-42: On a payment with a refund that Stripe itself failed (a failed row with a Stripe refund id), no change, check-out, void, cancellation or no-show sends a new card refund. The money counts as returned at the desk: the previews, `heldDeskMinor`, the `REFUND_TO_RECORD` notice and the emails say so. The open failed refund covers it, for the part that is due. When more goes back than the open failed refunds cover, the rest is saved as a failed refund that was never sent (`not_sent`), so the desk can record it too. Money of another card payment still goes back to its card.

### All parts

- AC-32: `./mvnw verify` passes. TC-024-01 to TC-024-06 and TC-025-01 to TC-025-04 are written and pass. The tracker, `test-cases.md` and `architecture.md` are updated.

## Assumptions

Not asked one by one in the session.

- A reschedule moves the check-in date later only. An earlier check-in date is a Modify.
- The limit of 2 is an app setting, not a branch setting.
- The changes take no idempotency key. A repeated request is refused as `BOOKING_CHANGED`, an extension as `NOTHING_CHANGED`.
- A room block or an inactive room on the new dates counts as "room not free".
- The stay check of a booking applies: a change that needs new nights is refused when the room type is inactive or the branch is closed.
- Guest count is one number (`adults` = guests, `children` = 0), as every booking stores it (Spec 10 decision 1).
- A Supervisor's own date changes also add to the count.
- The change history on `/manage` (S04) is not part of 2e. The audit entries are ready for it.
- Early checkout sends no `BOOKING_CHANGED` email; the bill email covers it.
- Emails are English only, as all emails today.
- `/manage` reads the stored total, so a balance raised by staff shows without a change to the page. Not checked in the code.

## Open decisions

- The S02 edits: done (owner, 2026-12-31). Item 11 has the new email, and correcting the email is item 63.
- Oversold nights (Spec 04 audit, A-1): decided by the owner (2026-12-27, see the Phase 2a decisions in the tracker). Giving a night back recounts its open rooms in the same transaction, so no room that does not exist goes on sale. Not built yet: it comes with Scope 47, and before that only a manual database change can oversell a night.
- The manage view's separate reads (audit item L-3 in the tracker) were said to need `REPEATABLE READ` once staff change dates. Done in Part 1: both views read one snapshot.
- A closed Stripe payment can come back once after staff change a balance (tracker, Phase 1d). Known and accepted so far. Owner.

## How to build it

Merge the backend parts first. Release 2e together with 2a to 2d.

1. **Part 1, reschedule and modify.** One price method for a changed stay: extend `PriceCalculator.shorten` to take a new list of nights and a guest count. A change service in `reservations/`: lock the reservation, the room and the inventory in that order; run the stay checks; work out the added and removed nights; rebuild nights, tax lines and totals; check the room; count and override; settle the money through `changeWithoutOpenPayment` and `refundAbove`; move the token expiry; write the audit entry, the notice and the email. The preview endpoint and the two POSTs. `StaffReservationDetails` gains its three fields. Tests.
2. **Part 2, extend.** The same service, with the in-house room check and without the check-in rules.
3. **Part 3, correct the email.** A method in `ManageTokenService` that ends the live tokens of a reservation, the two emails, the endpoint. Tests.
4. **Part 4, the Reschedule and Modify dialogs.** Replace the `notAvailable` placeholders in `features/front-desk/sections/actions.ts`; add the new error codes to `problems`.
5. **Part 5, Extend stay and Correct email.** Two more actions on the same dialog pattern.

This spec touches money, permissions and personal data. A check by a fresh session for undecided values is worth it before the build.
