# Spec 07 — Stay (Phase 2b)

Status: Ratified
Scope items: 29, 30, 31, 36; 35 for today and later; the early checkout part of 24; cash and external card payments and their refunds from 28; the early checkout refund email of 11
Date: 2026-12-28

This is the second of five Phase 2 parts: 2a queue and rooms, 2b stay, 2c desk money, 2d staff bookings, 2e changes.

## What we are building

Front desk staff handle a stay from arrival to departure. They check the ID, check the guest in, move the guest to another room of the same type, take cash or terminal payments, and check the guest out, early if needed. The room then goes into Cleaning and becomes Available by itself. Staff see arrivals, departures, in-house guests, a room board and a calendar. The guest sees the stage of the stay and the room on `/manage`.

Eight parts, each on its own branch: five backend, then three frontend (see "How to build it").

### What moved between the parts of Phase 2

| Item | Was in | Now in |
| --- | --- | --- |
| Cash and external card payments, after check-in | 2c | 2b |
| Settling an outstanding balance by paying it | 2c | 2b |
| Recording waiting refunds of cash and external card payments | 2c | 2b |
| Early checkout | 2e | 2b |
| Charges, bank transfers with a receipt photo, payments recorded before check-in | 2c | 2c |
| Extend, reschedule, modify, Supervisor override | 2e | 2e |

## Language we agreed on

Arrivals, In-house, Departures, Room transfer and Balance keep their meaning from Spec 06.

- **Check-out**: the guest leaves on or after the check-out date, by the branch's date. Leaving on an earlier date is an **early checkout**.
- **Overdue guest**: still checked in after the check-out date has passed. The guest stays in Departures and the room stays Occupied, so the next guest cannot check in to it.
- **Stage**: not arrived, checked in, or checked out. It is shown next to the status, which stays Approved during and after the stay.
- **Available**: a room's state on the board for one date. **Assignable**: free on every night of one booking. A room can be Available today and still not assignable.
- **Outstanding balance**: the debt recorded when a pay-after-checkout guest checks out without having paid in full. It blocks new bookings by that email at every branch. The plain **balance** is what any open booking still owes.

## Decisions made

All by the owner on 2026-12-28, in the `/architect` session.

1. **Room transfer and the double assignment rule.** Migration `V5` leaves checked-out bookings out of `no_double_assignment`. Staff pick a free room of the same room type, which includes the theme. If it was taken meanwhile, the server refuses and the page shows the rooms still free. The system never picks another room by itself. Reason: the constraint compares whole stays, so a guest of 1 to 5 January could not move on the 3rd into a room whose earlier guest left on the 3rd.
2. **Desk payments in 2b: cash and external card only.** They are recorded after check-in, and after check-out for an outstanding balance, up to the balance owed. Reason: without them a pay-after-checkout guest would stay blocked until 2c. A bank transfer needs a private receipt upload, which no code has yet.
3. **Early checkout is built in 2b.** Reason: guests who leave early are a common case, and a plain check-out would keep money for nights not stayed.
4. **Waiting refunds of cash and external card payments are recorded in 2b.** Reason: early checkout creates them, and otherwise money leaves the desk without a record.
5. **Check-in window.** On the check-in date only. Before the branch's check-in time it is allowed, with a note, when the room is ready. After the date has ended it is refused, even when the no-show job has not run yet, as for assigning (Spec 06 decision 9).
6. **The room board starts at today.** Departs from Scope 35, which says "for any date". Reason: a booking keeps only its current room, so past dates would be wrong after a transfer. Past occupancy belongs to the reports.
7. **Undo check-in**, Receptionist or higher, with a reason, until the check-in date ends in the branch. New audit action `CHECK_IN_UNDONE`. Reason: a wrong click would otherwise cost a guest who has not arrived one night. There is no undo for check-out, because it can create a debt, send refunds to a card and start the cleaning. A confirmation step protects it.

## Where every value comes from

| Value | Source | Status |
| --- | --- | --- |
| Stage | `reservations.checked_in_at`, `checked_out_at` | Decided |
| ID document type | Staff choice: Passport, Driver's license, National ID, Other. The number is never stored | Decided |
| "Today" | Injected `Clock` in the branch timezone | Decided |
| End of the check-in window | End of the check-in date, branch timezone (S08) | Decided |
| "Check-in starts at" note | `branches.check_in_time` | Decided |
| Cleaning time | `system_settings.cleaning_minutes`, branch value, else global | Decided |
| Cleaning countdown | `rooms.cleaning_until` | Decided |
| Room is ready | `housekeeping_status`, and a cleaning whose `cleaning_until` has passed counts as over | Decided |
| Nights and total after an early checkout | Stored `reservation_nights` rates and `reservation_tax_lines`. For a tax rule that covers only some dates, the dates of its `tax_rules` row (`tax_rule_id`) | Decided |
| Refund amount, card and desk | Succeeded payments, newest first, minus waiting and succeeded refunds (schema section 7) | Decided |
| Payment amount, terminal reference | Typed by staff. The server checks the amount against the balance | Decided |
| Outstanding amount | New total minus net paid, at check-out | Decided |
| Manage link expiry | End of the new check-out date plus `app.booking.manage-link-grace` | Decided |
| Rooms for a transfer | `rooms`, `room_blocks`, `buildings`, and bookings not checked out that overlap the remaining nights | Decided |
| Board status | Schema section 5, "Room status on a date" | Decided |
| Available rooms count | The board's Available rooms for today | Decided |
| Arrivals, in-house, departures | `reservations`: dates, `checked_in_at`, `checked_out_at` | Decided |
| Calendar colours | `room_type_inventory`, for the nights it holds (about 26 ahead) | Assumed |
| Who gets `BALANCE_OUTSTANDING` | Active Branch Managers of the branch | Assumed |

## Acceptance criteria

### Access

- AC-1: Every new staff endpoint answers 401 when signed out and works for all four staff roles. Another branch's booking or room gets 404. A Super Admin must name the branch for lists, the board and the calendar (400 without it).

### Check-in

- AC-2: "ID verified" stores the document type, who and when, and writes `ID_VERIFIED`. Without it, check-in gets 409.
- AC-3: Check-in works only on an Approved booking, on its check-in date. Earlier or later gets 409 with its own code, also when the no-show job has not run yet. Before the branch's check-in time it works, and the page shows a note.
- AC-4: Check-in gets 409 while the room is being cleaned or another guest is still checked in to it. A cleaning whose time is over does not block.
- AC-5: Check-in sets the time, writes `GUEST_CHECKED_IN`, and the room shows Occupied. Two staff at once: one succeeds, the other gets 409. The no-show job never closes a checked-in booking.
- AC-6: Undo needs a reason and a guest who is checked in and not checked out. It works until the check-in date ends in the branch. It clears the check-in and the ID check, starts no cleaning, keeps the room and the payments, and writes `CHECK_IN_UNDONE` with the employee and the reason.
- AC-7: Rows and details carry the stage. For a checked-in guest, Release, Cancel and No Show are off, with the reason shown.

### Desk payments and refunds

- AC-8: Staff record cash, or external card with a reference, only for a guest who has checked in. An amount above the balance, zero, or a missing reference is refused. `PAYMENT_RECORDED` is audited with the method and the amount, never the reference.
- AC-9: A repeated request with the same idempotency key saves one payment. Two different payments at once never exceed the balance.
- AC-10: Before a desk payment or a check-out, the guest's open online payment is closed at Stripe, with no transaction open. If it was already charged, it is recorded and staff get 409 to confirm the new amounts. If Stripe does not answer, nothing is saved (503).
- AC-11: "Refunds to record" lists the branch's waiting cash and external card refunds with booking, guest, amount and method. Staff can record each one once. The amount is fixed, and an external card needs a reference. Two requests at once: one succeeds, the other gets 409. `REFUND_RECORDED` is audited without the reference.
- AC-12: A new waiting refund sends `REFUND_TO_RECORD` to every active employee of the branch, except the person who caused it.
- AC-13: Every text about a refund, for staff and guests, separates money returned to the card automatically from money the desk returns. This includes the Cancel and No Show dialogs, the guest's Cancel dialog and the closing emails.

### Check-out and cleaning

- AC-14: Check-out first shows the final total, the amount due, the card refund and the desk refund. If any of them changed before the confirmation, also because midnight passed, the server answers 409 and saves nothing.
- AC-15: A guest who owes money after the new total gets 409, unless they chose pay after checkout.
- AC-16: A pay-after-checkout guest who owes money can leave. An `OPEN` outstanding balance is saved, `BALANCE_RECORDED` is written, the branch's Managers get `BALANCE_OUTSTANDING`, and that email can no longer book at any branch.
- AC-17: Payments after check-out reduce the debt. At 0 it becomes `SETTLED`, `BALANCE_SETTLED` is written, and the email can book again.
- AC-18: Early checkout sets the check-out date to the departure date, with at least one night. It removes the unused nights, puts them back on sale, and recalculates the total and the taxes from the stored rates. `required_payment_minor` does not change. The manage link's expiry follows the new date. `RESERVATION_MODIFIED` holds the old and new dates and totals.
- AC-19: Money paid above the new total is refunded, newest payment first, reason `EARLY_CHECKOUT`. The guest gets one email with the amounts. No shown balance goes below 0 while a refund waits. Check-out does not wait for the refund.
- AC-20: Check-out writes `GUEST_CHECKED_OUT` and puts the room into Cleaning for the branch's cleaning time (`ROOM_CLEANING_STARTED`). With 0 minutes the room is ready at once. A second check-out gets 409.
- AC-21: A job every minute makes finished rooms ready and writes `ROOM_CLEANING_FINISHED`. Two app instances never do it twice.

### Transfer

- AC-22: The room list has only active rooms of the same type that are ready, not blocked, in an `ACTIVE` building, with nobody checked in, and free for the remaining nights. A room whose earlier guest has checked out is included.
- AC-23: Transfer needs a checked-in guest and a reason. The guest moves, the old room goes into Cleaning, the price and the nights stay the same, and `ROOM_ASSIGNED` holds the old room, the new room and the reason.
- AC-24: Two guests moved to one room at once: one succeeds, the other gets 409, never 500. The page then shows the rooms still free. After `V5` the database still refuses two overlapping bookings that have not checked out.

### Lists, board and calendar

- AC-25: Arrivals, In-house and Departures are right for today in branch time and can be searched by number, guest name and email. Overdue guests are marked and come first in Departures. The dashboard also counts departures, in-house guests and available rooms.
- AC-26: The board shows each room's status for today or a later date, in the order Unavailable, Occupied, Cleaning, Reserved, Available. A past date gets 400. It has counts, filters by building and room type, a cleaning countdown, and a side panel with the guest, booking and dates.
- AC-27: The calendar shows a day green when any room type has a room left and red when none has. Days without data are neutral. A click shows that day's arrivals and departures.

### Pages

- AC-28: `/manage` shows the stage, and the room and building after check-in. Cancel is then off with the reason. A guest who left owing money is told to pay at the hotel. Since Spec 14 AC-25 they can pay online while their debt is open.
- AC-29: One press sends one request. After a timeout or a lost connection the page says that the result is not known and never sends again by itself. Dialogs work by keyboard, and all texts are in the message files. No guest data enters a URL.

## Assumptions

Listed in the plan the owner confirmed, not asked one by one.

- Check-in and check-out send the guest no email. Only an early checkout that returns money does.
- An overdue guest is not charged for extra nights. Extending a stay comes in 2e.
- A transfer is refused once the check-out date has come.
- A room in a closed building shows as Unavailable, unless a guest is still in it. A retired room shows as Unavailable, as in the schema.
- The ID check can be repeated until check-in, for example to correct the document type. Each time is audited.
- After an early checkout with a refund the payment status is "Partially refunded", as the formula of Spec 03 gives.

## Known limits

- A payment recorded by mistake cannot be corrected (see Open decisions).
- An overdue guest's room is not counted out of the inventory, so a later booking can be assigned to it. That guest is refused at check-in until the room is free, and staff assign another room.
- A guest who arrives after midnight is a No Show. Moving the date before midnight needs Reschedule (2e).
- With an open online payment and Stripe unreachable, staff can neither record a desk payment nor check that guest out until Stripe answers.
- A guest with a full payment under dispute would owe money and could not check out. Dispute events arrive in Phase 3 and must settle this.

## Open decisions

None blocks 2b. All belong to the owner.

- **A down-payment guest leaves without paying.** S08 refuses that check-out, so the room would stay Occupied for ever. No document gives a way out. Decide before production.
- **A payment recorded by mistake.** Suggested for 2c, with undoing a wrong refund record.
- **Going live.** With 2a and 2b only, staff cannot extend a stay, move a late arrival's date, enter a walk-in, or record a bank transfer. Suggested: wait for 2c to 2e.
- **Project documentation.** Scope 35 still says "any date", and S14 and Spec 06 place some of these items in other parts. Changing the document needs the owner's go.

## Schema

Approved by the owner on 2026-12-28, in `hotel_schema_v4.1.md`:

- `V5`: `no_double_assignment` counts only bookings with `checked_out_at` empty. `ReservationRepository.findTakenRoomIds` needs the same condition.
- Audit action `CHECK_IN_UNDONE` (a plain string, no migration).

## How to build it

Every change locks the reservation first, then the room. A transfer locks its two rooms in id order. Stripe is called with no transaction open. Merge the backend parts before the frontend parts that call them.

1. Backend, `feature/29-check-in`: AC-1 to AC-6, and the API side of AC-7, AC-25 and AC-28. ID check, check-in, undo, the stage in the staff rows, the details and the manage answer, the three lists as a filter of the existing search, and the new counts except available rooms.
2. Backend, `feature/28-desk-payments`: AC-8 to AC-12, and the API side of AC-13 (the money held, split into card and desk). Extends `PaymentService`. Undo makes the Cancel dialog's text wrong for cash (audit 18, A-8), so the split belongs here and not in 2c.
3. Backend, `feature/30-check-out`: AC-14 to AC-21, and AC-10 for check-out. A preview and the check-out itself, the price from stored rates, a partial refund beside `refundAll`, `OutstandingBalanceService`, `cleaningMinutes` in `BranchSettings`, the email, and the cleaning job in `rooms/`. The scheduler pool grows from 6 to 7.
4. Backend, `feature/31-room-transfer`: AC-22 to AC-24, with `V5`.
5. Backend, `feature/35-room-board`: the API side of AC-26 and AC-27, and the available rooms count of AC-25. The board sits in `reservations/`, because `rooms` cannot depend on it.
6. Frontend, `feature/29-check-in`: AC-7, AC-25, AC-28, and the check-in dialogs.
7. Frontend, `feature/30-check-out`: the dialogs and pages of AC-8 to AC-19.
8. Frontend, `feature/31-transfer-and-board`: AC-22, AC-24, AC-26, AC-27.

AC-1 applies to every backend part and AC-29 to every frontend part.

After each part, update `context/test-cases.md` (TC-029-01 to -04, TC-030-01 to -04, TC-031-01, TC-035-01, TC-035-02 without past dates, TC-036-01, TC-027-01) and `context/progress-tracker.md`.
