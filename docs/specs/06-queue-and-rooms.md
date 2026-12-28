# Spec 06 — Queue and rooms (Phase 2a)

Status: Implemented
Scope items: 21 (branch data), 23, 26, 27, 34, 37 (also the approval, no-show and Pending expiry emails of 11)
Date: 2026-12-26

This is the first of five Phase 2 parts: 2a queue and rooms, 2b stay, 2c desk money, 2d staff bookings, 2e changes.

> **Do not release 2a to real guests without 2b.** Check-in arrives in 2b. Until then every Approved booking becomes a No Show at the end of its check-in date and is refunded in full.

## What we are building

Front desk staff work with real bookings for the first time. They find and open any booking of their branch, assign a room to a Pending one, release that room, cancel the booking, or mark a No Show. A job closes overdue bookings every 15 minutes. Staff get in-app notices, and the guest gets an email for each outcome.

Six parts, each on its own branch:

1. Read bookings, and leave closed buildings out of the inventory (backend)
2. Notices (backend)
3. Actions: assign, release, cancel, No Show, refund again (backend)
4. No-show and Pending expiry job (backend)
5. Desk pages (frontend)
6. Desk actions (frontend)

## The five parts of Phase 2

| Part | What it covers | Scope |
| --- | --- | --- |
| 2a Queue and rooms | This spec | 21, 23, 26, 27, 34, 37 |
| 2b Stay | ID check, check-in, check-out, cleaning job, room board and calendar, arrivals and departures, same-type transfer | 29, 30, 31, 35, 36 |
| 2c Desk money | Charges, cash, transfer and terminal payments, refunds to record, settling outstanding balances, returning a failed card refund by cash or transfer | 28, 32 |
| 2d Staff bookings | Walk-in and phone bookings, resend confirmation email | 22, resend part of 33 |
| 2e Changes | Reschedule, modify, extend, early checkout, Supervisor override | 24, 25, 41 |

Order: check-in needs an assigned room; the database accepts charges only for a checked-in guest; walk-ins pay at the desk; a shortened stay may need a cash refund.

Not in Phase 2: invoice and receipt PDFs (16, rest of 33) and the check-in reminder email stay in Phase 5. Voiding charges (38) and room-type changes (40) stay in Phase 3, so between 2c and Phase 3 a wrong charge cannot be corrected.

## Language we agreed on

- **Date change**: any change to the check-in or check-out date before check-in, by Reschedule or Modify. A guest-count change, an extension after check-in and an early checkout do not count (2e).
- **Room transfer**: moving a checked-in guest to another room of the same type. The old room goes into Cleaning (2b).
- **Release room**: before check-in, the assigned room is freed and the booking returns to Pending. Staff then assign another room.
- **Arrivals**: Approved bookings due today and not checked in. Pending bookings due today appear only in the Pending queue.
- **In-house**: checked in and not checked out. **Departures**: in-house guests whose check-out date is today or already past.
- **Balance**: room total, plus charges that are not voided (with their tax), minus net paid. Charges join in 2c. A closed booking owes 0.
- **Refund to record**: a waiting automatic refund of a cash, bank transfer or external card payment (2c). A failed card refund is not one.
- **Closed building**: any building whose status is not `ACTIVE`, so `INACTIVE` and `UNDER_RENOVATION`.

## Decisions made

All by the owner on 2026-12-26, in the `/architect` session.

1. **Split of Phase 2**: 2a to 2e as above, one spec each. Scope 41 moves to 2e, because it is the same action with one extra rule and S14 does not place it.
2. **Who receives a notice**:

   | Notice | Who gets it |
   | --- | --- |
   | `NEW_BOOKING`, `BOOKING_CANCELLED`, `RESERVATION_APPROVED`, `RESERVATION_NO_SHOW`, `RESERVATION_AUTO_CANCELLED` | Every active employee of the branch |
   | `REFUND_FAILED` | The branch, plus every active Super Admin. Super Admins only when the refund has no booking |
   | `PAYMENT_ORPHAN_REFUNDED` | Super Admins only: the payment has no reservation, so no known branch |
   | `EMAIL_FAILED`, email about a reservation | The branch, plus every active Super Admin |
   | `EMAIL_FAILED`, any other email | Super Admins only |

   The person who acted gets no notice of their own action. Super Admins get problems only. Read is personal. Someone who joins later does not see older notices. Reason: no document names the recipients; the schema and S04 disagree on failed emails, and the desk can call the guest.
3. **No sample data in desk sections**: unbuilt sections and actions say "not available yet". The Supervisor, Manager and Super Admin sections of their own keep sample data until Phases 3 and 4, with a visible "Sample data" label. Reason: real and invented guests must not look the same on one page.
4. **Release room**: Receptionist or higher, Approved and not checked in, until the check-in date ends in the branch timezone, reason required. The nights stay claimed, no money moves, and it is not a date change. The guest gets no email: S04 shows guests their room only after check-in. Reason: the schema and S03 tell staff to move a booking off a room before blocking it, but no document gives them an action for it.
5. **Search text travels in the request body** (`POST /api/v1/staff/reservations/search`). Reason: in a URL, guest names and emails would reach server logs.
6. **One branch at a time**: Receptionist, Supervisor and Manager always get their own branch. A Super Admin must name one; "All" asks for a branch in desk sections. Reason: "today", the currency and the rooms mean something only within one branch.
7. **Notices store the reservation number**, never the guest's name or email. Reason: anonymizing a guest does not reach `notifications`.
8. **An open card payment is closed at Stripe first**, with no transaction open, for staff cancel, No Show and the job, as guest cancel does (Spec 04).
9. **No assigning after the check-in date has ended**, even when the job has not run yet.
10. **Rooms in a closed building are neither assignable nor sold.** The inventory count leaves them out. Reason: excluding them from assignment alone would let guests pay for rooms staff can never assign. An Approved booking already in such a building keeps its room; staff can release it. Closes the "Closed buildings" question of 2026-12-14.
11. **A failed card refund is repeated as a new refund to the same card** ("Refund again", 2a). For a card that can no longer receive money, 2c adds recording the return by cash or bank transfer. See "Decided for 2c".
12. **New audit action `ROOM_RELEASED`**, added to the schema file's list.

## Where every value comes from

| Value the feature needs | Source | Status |
| --- | --- | --- |
| Booking and guest details, dates, prices | `reservations`, `reservation_nights`, `reservation_tax_lines` | Decided |
| Paid, balance, payment status | `PaymentService.totals`; a closed booking owes 0 | Decided |
| Refund status in the details | `payments` refund rows | Decided |
| Branch name, currency | `branches` | Decided |
| "Today" | Injected `Clock` in the branch timezone | Decided |
| Branch list for a Super Admin | `GET /branches` (active branches only) | Decided |
| Room type and theme names | `RoomTypeService.names` | Decided |
| Pending count | Every Pending booking of the branch | Decided |
| Arrivals count | Approved, check-in date today, `checked_in_at` empty | Decided |
| Assignable rooms | `rooms`, `room_blocks`, `buildings`, and Approved bookings that overlap the stay | Decided |
| No-show cutoff | End of the check-in date, branch timezone (S08) | Decided |
| Job interval, 15 minutes | S08; new setting | Decided |
| Job batch, 100 | Schema section 7; new setting | Decided |
| Refund amount | `PaymentService.refundAll`; for "Refund again", the failed refund's own amount | Decided |
| Notice recipients | Active `employees`, by branch and role | Decided |
| Approval email: name, number, branch, dates | `reservations`, `branches` | Decided |
| Page refresh, 60 seconds and on focus | No document gives a number | Assumed |
| Page size 20, maximum 100 | Same as `RoomTypeController` | Assumed |

## Acceptance criteria

The numbers follow the order in which the criteria were agreed, so AC-38 to AC-41 sit in earlier parts.

### Part 1: read bookings (backend)

- AC-1: Every `/api/v1/staff/**` endpoint answers 401 when signed out and works for all four staff roles.
- AC-2: A booking or a `branchId` of another branch gets 404. A Super Admin can open any booking, and gets 400 on a search or a summary without `branchId` and 404 for a branch that does not exist.
- AC-3: Search matches the start of a reservation number, or any part of a guest name or email, ignoring case. `%` and `_` match literally. Status and a check-in date range narrow it further. A date before 1970 or after 9999 gets 400.
- AC-4: Pending results come earliest check-in first; all others come latest check-in first. Paging is stable. `size` defaults to 20, and over 100 or under 1 gets 400.
- AC-5: A row shows reservation number, guest name, room type, theme, dates, status, payment status, paid, balance, room number and building name (room numbers repeat between buildings; added 2026-12-27). Payment status, paid and balance equal those on the guest's manage page.
- AC-6: The details add contact data, special requests, price lines, tax lines, payment option, refunds with amount and status, who approved, and the cancellation code and reason. They also carry the ids the actions need: the branch, and for each refund its id and whether "Refund again" takes it. No token, Stripe id, idempotency key or any other internal field appears.
- AC-7: The summary returns the branch name, the currency, today, and the Pending and Arrivals counts. "Today" changes at midnight in the branch timezone.
- AC-41: The inventory job does not count a room in a building that is `INACTIVE` or `UNDER_RENOVATION`, so search and booking cannot sell it. When more rooms are booked than remain, `total_rooms` stops at `booked_rooms` and an error is logged, as today.

### Part 2: notices (backend)

- AC-8: An online booking (`NEW_BOOKING`) and a guest cancellation (`BOOKING_CANCELLED`) each notify every active employee of that branch once. Pending, suspended and deactivated staff, other branches and Super Admins get nothing.
- AC-9: A failed card refund notifies the branch and all active Super Admins, once per failed refund. When the refund has no booking, only Super Admins are notified.
- AC-10: A refunded payment without a booking notifies Super Admins only.
- AC-11: An email that fails its fifth try notifies the branch and Super Admins when it is about a reservation, otherwise Super Admins only. An email stopped on purpose, or whose link expired before sending, notifies nobody.
- AC-12: A notice is saved in the transaction of its event, so a rollback leaves neither. It holds no guest name, email or token.
- AC-13: Staff list only their own notices, newest first and in pages, read their unread count, and mark one or all as read. Another person's notice gets 404.

### Part 3: actions (backend)

- AC-14: The room list of a booking has only active rooms of its room type and branch, in an `ACTIVE` building, with no unreleased block and no Approved booking on any night of the stay. Each room shows its number and its building.
- AC-15: Assigning sets the room, `APPROVED`, who, when and the no-show cutoff. It writes `RESERVATION_APPROVED` with the employee, notifies the rest of the branch, and queues one approval email that names no room number. No payment is needed first.
- AC-16: A room of another type or branch, a retired or blocked room, or a room in a closed building is refused. A room that is taken on any night gets 409.
- AC-17: Two receptionists assign one room to overlapping bookings at once: exactly one succeeds and the other gets 409, never 500.
- AC-18: Assigning a booking that is not Pending, or whose check-in date has ended in the branch timezone, gets 409.
- AC-19: Release needs a reason, an Approved booking, no check-in and a check-in date that has not ended in the branch timezone (owner decision, 2026-12-27: later, no room could be assigned again and a no-show would be recorded as a cancellation). It clears the room, the approval and the cutoff, sets `PENDING`, keeps the nights and the money, and writes `ROOM_RELEASED` with the reason. Assigning again for the same dates sends no second approval email.
- AC-20: Staff cancel works on Pending and Approved bookings before check-in, with an optional note. It frees the remaining nights, refunds everything held, stores `STAFF_REQUEST` and the employee, notifies the rest of the branch and emails the guest. A second attempt gets 409.
- AC-21: No Show by hand works on Approved bookings from the check-in date on, and gets 409 before it. It frees the remaining nights, refunds everything held, writes `RESERVATION_MARKED_NO_SHOW` with `auto: false`, notifies the rest of the branch and emails the guest. No outstanding balance is created.
- AC-22: Card refunds go to Stripe. Refunds of cash, transfer and external card payments stay `PENDING`.
- AC-23: A guest's open card payment is closed at Stripe before a cancel or a No Show. If it was already charged, it is recorded and refunded.
- AC-24: No endpoint deletes a booking.
- AC-38: "Refund again" on a failed card refund creates a new waiting refund with the same amount, reason and payment, and the refund job sends it. The failed row stays unchanged. Receptionist or higher, own branch; `REFUND_ISSUED` is audited with the employee.
- AC-39: Each failed refund can be repeated once. Two requests at the same moment create one refund, and the other gets 409. If the new refund fails, that one can be repeated. A refund that has not failed, or whose payment is disputed or charged back, gets 409.

### Part 4: no-show and Pending expiry job (backend)

- AC-25: An Approved booking without check-in is untouched at 23:59 of its check-in date and becomes `NO_SHOW` from 00:00, branch time. The audit row is `SYSTEM` with `auto: true`.
- AC-26: A Pending booking is cancelled at the same moment with `PENDING_EXPIRED`, also when only a down payment was paid.
- AC-27: Both free the remaining nights, refund everything held, notify the branch and email the guest. A checked-in guest is never touched.
- AC-28: One failing booking does not stop the others. Two app instances, or a second run, never process a booking twice.

### Part 5: desk pages (frontend)

- AC-29: On all four role pages, the queue, reservations, details and notices show API data only, with working loading, empty and error states.
- AC-30: Unbuilt desk sections and actions say "not available yet". No invented guest appears in a desk section. The dashboard shows Pending and Arrivals only.
- AC-31: Every other staff section still on sample data shows a "Sample data" label.
- AC-32: The Super Admin branch filter lists real branches. "All" shows "Choose a branch" in desk sections.
- AC-33: The bell shows the unread count, and a notice opens its booking or section. Search text and guest data never enter a URL.

### Part 6: desk actions (frontend)

- AC-34: Assign, Release, Cancel and No Show work from the row menu and the details, then refresh the list and the counts.
- AC-35: A 409 explains what changed and reloads the booking. A double click sends one request.
- AC-36: No Show is disabled before the check-in date, with the reason shown.
- AC-37: Every new text sits in the message files (English now; translations come in Phase 5), and the dialogs work by keyboard.
- AC-40: The details show "Refund again" next to a failed card refund that was not repeated yet, and nowhere else. They then show the new refund's status.

## Decided for 2c

Built earlier, with Spec 08 (2026-12-28), which also limits "Refund again" to refunds that Stripe itself has not failed. An email to the guest and undoing a wrong record stay in 2c.

Recording a failed card refund as returned another way (owner, 2026-12-26). It is not part of 2a.

- Staff return the money outside the system, by cash or bank transfer, then record it on the failed refund: the method, plus a reference for a transfer. The amount is filled in and fixed. No bank details are typed in.
- It becomes a `REFUND` row with provider `MANUAL`, reversing the card payment. The failed row stays as history. Receptionist or higher, as in Scope 28.
- The `check_refund` trigger refuses such a row today, because provider and method must match the payment. A forward migration in 2c allows it only when the payment has a failed card refund and the new row is cash or bank transfer. The total still may not exceed the payment, and a disputed payment is still refused. The schema file changes with that migration.
- After it is recorded, "Refund again" is refused for that amount.
- Remaining risk: the guest can still dispute the card payment with the bank afterwards. The recorded refund and its reference are the hotel's evidence.

## Notes for 2b and 2c

Found by the audit of Part 6 (2026-12-27, report 18). Neither can happen before those phases.

- 2b, check-in: the server refuses Release, Cancel and No Show once the guest is checked in, but the row and the details do not say that a guest is checked in. Add that field, and switch the three actions off with their own reason.
- 2c, cash and bank transfer: the Cancel and No Show dialogs say that the money held is refunded automatically. That is true for cards only. Have the server send the amount held in two parts, card and manual, and tell staff what to hand back.

## Assumptions

- Staff see full guest contact details, as S04 shows.
- The guest cancellation email is reused for staff cancel. Its open-payment line says "when you cancelled" and gets neutral wording.
- The approval email points to the link in the confirmation email and carries no new link.
- A Super Admin cannot pick a closed branch in the filter yet, because `GET /branches` lists active ones only.
- The date filter works on the check-in date.
- Browser tests for dialogs that become unavailable (reschedule, check-in, record payment) are removed in Part 5 and return in 2b to 2e.

## Known limits

- Until 2b, no booking can be checked in (see the warning at the top).
- Until 2c, a guest whose card can no longer receive money keeps a failed refund: "Refund again" will probably fail too.
- The first run of the job on a dev database closes every overdue test booking, sends the emails to Mailpit and refunds the Stripe test payments.

## Open decisions

- None that block 2a.

## How to build it

1. Part 1, backend, branch `feature/23-desk-reservations`: the staff controller and service in `reservations/`, the search query with escaped wildcards, the details and summary DTOs, `CurrentStaff` checks, and the paid and balance rule shared with `ManageBookingMapper`. Add the building status to `RoomRepository.countPerNight`. Tests for AC-1 to AC-7 and AC-41.
2. Part 2, backend, branch `feature/37-staff-notices`: a notice service and its endpoints in `notifications/`, recipients from an `auth/` service, and the points in `ReservationService`, `RefundService.fail`, `StripeWebhookService` (orphan refund, refund without a row) and `EmailOutboxProcessor` (fifth failure only). `payments` and `notifications` must not depend on `reservations` in a circle; publish an event where they would. Tests for AC-8 to AC-13.
3. Part 3, backend, branch `feature/27-assign-room`: the actions, stable error codes for the 409s, an audit method for employees with before and after values, and the approval and no-show emails. Guest cancel, staff cancel and No Show share one closing path. Map a hit on `no_double_assignment` to 409. Check for an existing approval email of the same dates before queueing, because a repeated `dedupe_key` fails the transaction. For "Refund again", store the failed refund's id in the new row's `idempotency_key`: its unique index allows one repeat. Before repeating a row that has no Stripe refund id, ask Stripe whether it has one, so a lost answer is not refunded twice. Tests for AC-14 to AC-24, AC-38 and AC-39.
4. Part 4, backend, branch `feature/34-no-show-job`: the ShedLock job with its two settings, one transaction per booking through the same closing path, and the expiry email. Tests for AC-25 to AC-28.
5. Part 5, frontend, branch `feature/23-desk-pages`: the desk API with Zod checks, `FrontDeskProvider` on real data, the unavailable state, the label, the branch filter and the bell. Tests with mocked calls for AC-29 to AC-33.
6. Part 6, frontend, branch `feature/27-desk-actions`: the dialogs. Tests for AC-34 to AC-37 and AC-40.
7. Update `context/test-cases.md` (TC-023-01, TC-026-01, TC-026-02, TC-027-01 to -05, TC-034-01 to -06, TC-037-01, TC-021-10, TC-021-11, TC-011-02) and `context/progress-tracker.md` after each part.

Merge the backend parts before the frontend parts that call them.
