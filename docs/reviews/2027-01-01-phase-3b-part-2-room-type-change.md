# Review: Spec 13 Part 2, room-type change (backend), 2027-01-01

Reviewed by Opus, written by Sonnet (different models, both Claude). 21 files, `origin/main...a3e0874`.
Verdict: CHANGES

No wrong result was found in the code. One Major: the money rules of the change have no test. The app and the test suite were not run, as the brief asked. All paths are in `hotel-reservation/`; `.../` is `src/main/java/com/esplenin/hotel_reservation/`.

## Major · No test changes the room type of a booking with a gift, a waiting desk refund or a failed card refund · .../reservations/RoomTypeChangeService.java:143

What happens: approving returns what is held above the kept amount (143), tells the desk about cash to return (145), and keeps a dearer bill from refunds that still wait at the desk (146). The code is right, but three wrong versions would pass every test:
- the plain bill in place of `keptMinor` in line 143: a guest with a gift of 50 who moves to a cheaper room gets 50 too little back;
- line 146 deleted: the guest is handed cash that the preview had already counted towards the dearer room, and then owes it again;
- line 145 deleted: nobody at the desk hears that cash has to go back.

The preview uses the same method as the other stay changes, and `GoodwillMoneyTests` covers that one with a gift. The lines above are a copy for this change alone, so those tests do not reach them.
PROOF: `git grep -ln "room-type-change" a3e0874d -- src/test` → only `RoomTypeChangeTests.java`. In that file, `grep -nE "(gift|goodwill|ask|refund)\(|FAILED|REFUND_TO_RECORD|heldDesk" | wc -l` → `0`. Its only refund (line 232) is one plain card payment, and its only cash payment (line 332) is followed by a dearer room with nothing waiting. The mutations themselves were not run.
Fix: add three tests: a gift, then a cheaper room (refund and balance); cash paid and a cheaper room, which leaves a waiting refund and its notice, then a dearer room (what is left waiting, and the balance equals the preview); a failed card refund, then a cheaper room (the money goes back once). The verifier may be adding these now.
Cause tag: untested-rule

## Judged, no finding

- **Checked again under the lock.** Yes. `changeWithoutOpenPayment` asks the first function before Stripe and again after it locked the reservation (`.../reservations/ReservationService.java:465` and `:474`). That function reads the request and checks own request, needs a Manager, and still open. The second time runs in a new transaction that locks the reservation first, and `open-in-view` is off, so both rows are read fresh. Reject, withdraw, check-out and cancel take the same lock.
- **Old rows in the same transaction.** The amounts are worked out three times, the last time after the rooms and nights are locked. Rooms taken and rooms left are read from the database each time. `heldRooms` reads bookings that may have been loaded before the room lock, but a booking that moved into the room meanwhile covers today, so the first query of that method finds it.
- **Lock order.** Everyone takes reservation, rooms in id order, then nights. Check-out, stay change, transfer, assign and check-in follow it, and cancel, No Show and new bookings skip the rooms. The approval locks the nights of both types in one statement, by type and then date, as the inventory job does. All others touch one type in date order. The cleaning job locks rooms only. No circle was found.
- **Stay changes of bookings that never changed type.** The old price method passes the check-out date as the start of the new rate, so no night reaches the new branch. In `save` a booked night always has its old rate there, so the same rows are kept, deleted and added as before. The extra `flush` sends nothing that the query before it had not sent.
- **Bookings that did change type.** Each night keeps its own rate. A percentage tax is taken from the sum, a nightly tax from the number of nights. An added night costs today's price of the new type.
- **Nights slept in the old type.** They stay sold from it. Extension, early check-out, cancel and No Show touch only nights from today on, which are of the new type. Undoing a check-in and then moving the dates is safe only because an undo is refused after the check-in date (`.../reservations/DeskActionService.java:311`). Keep that rule.
- **Amounts.** `required_payment_minor` is not touched. Missing amounts answer `AMOUNTS_CHANGED`. A Super Admin, a Manager and a Supervisor may decide, as `needsManager` is false for this type.
- **What guests can read.** `RoomPlace` has a new field, the id of the type. `/manage` copies single fields by name and has none for it. The email holds the two type names and the totals, never the reason.

## Unplanned

Nothing that matters. `claimingRoom` and `heldRooms` moved to `ReservationService` so that both callers share them.

## Can be deleted

Nothing.

## Minor

- `.../reservations/ReservationService.java:915`: every concurrency failure now says `ROOM_TAKEN`, for assign and transfer too. Two cases are not about a taken room. The cleaning job can finish the cleaning of the wanted room between the first look and the lock, and the room is then free and ready. And `.../reservations/ApprovalService.java:269` also wraps the Stripe step, so a failure while that payment is saved says it too. Nothing is saved wrongly and the request stays open, but the approver may reject a request that would work at the next try. Fix: answer `CONFLICT` with "Please try again" when it is not the constraint or a lock failure, and wrap only the change itself.
- `.../reservations/ApprovalService.java:217`: a request in a closed branch would answer 500 instead of a `problem`. `listAll` refuses a closed branch (`.../rooms/RoomTypeService.java:70`) inside its own `@Transactional` method, which marks the whole read as failed, so catching the error does not help. Read in the code, not run. Nothing in the app can close a branch yet, and the same call makes the preview answer 404. Fix: offer no types when `branches.isActive` is false, before Phase 3 lets someone close a branch.
- `src/test/java/com/esplenin/hotel_reservation/RoomTypeChangeTests.java:59`: AC-19 asks for each status, and No Show is missing.
- `src/test/java/com/esplenin/hotel_reservation/RoomTypeChangeTests.java:94`: AC-20 is tested for a guest in house only. Missing: a blocked room, a room in a closed building, a room with an overdue guest still in it, and that a booking before check-in may take a room that is still being cleaned.
- `src/test/java/com/esplenin/hotel_reservation/RoomTypeChangeTests.java:276`: for the approval that loses, the test checks the request and the new type's nights, not its own room, price and old nights. AC-24 says that nothing changes. Compare a snapshot, as the preview test does.
- `src/test/java/com/esplenin/hotel_reservation/GoodwillRequestTests.java:407`: the test that counts queries for the list has goodwill requests only. The rooms are read in one go (`.../reservations/ApprovalService.java:378`), but one query for each row would not be noticed.
- `.../notifications/EmailTemplate.java:29`: 127 characters in one comment line, and `java.util.HashMap` is written in full at `src/test/java/com/esplenin/hotel_reservation/RoomTypeChangeTests.java:157`.

## Security

- S1 `.../reservations/ApprovalService.java:117`, `:156`, `:322` holds: role on the service, branch from the session, 404 for another branch on all three new routes and on approve. A room of another branch answers like one that does not exist.
- S2 not touched.
- S3 `.../reservations/dto/TransferRoomRequest.java:10` holds: a room id and 1 to 255 characters of storable text; the amounts are only compared, never used.
- S4 holds by the existing CSRF check, and the new route that changes something is tested without the token.
- S5 `.../reservations/RoomTypeChangeService.java:122` holds: price, taxes and refund are worked out by the server under the lock.
- S6 `.../reservations/RoomTypeChangeService.java:120` holds: rooms and nights are locked, the nights are claimed with the guarded update, and the database refuses a double room.
- S7 not touched.
- S8 `.../reservations/ReservationService.java:468` holds: Stripe is called with no transaction open, after every refusal was checked.
- S9 holds: no reason or remarks for the guest, and no guest data in the audit entry.
- S10 holds: one open request of this kind for each booking, and the rooms route is limited by the types of one branch.
- S11 `.../reservations/RoomTypeChangeService.java:135` holds: `RESERVATION_MODIFIED` with both types and rooms, and the entry of the decision.
- S12, S13 not touched.

SAFE BECAUSE: a booking changes its type only from today on, and every later release or claim starts today or later, so each night is sold from exactly one type. A model of these rules (200,000 random bookings with type changes, extensions, early check-outs, undone check-ins, new dates and cancellations) found no night sold from the wrong type. The same model failed at once when an undo was allowed on a later day. It is a copy of the rules in Python, not a run of the app, and it leaves out money and parallel requests: those were read in the code.

## After the fixes

Checked by Opus on `a9c379a..dfac254`, 7 files. The author of the fixes was not named to me; if it was Opus, this check is weaker. Everything was read in the code. I ran neither the app nor the tests. Line numbers in this section are those of `dfac254`.
Verdict: APPROVE

**Closed**

- Major, money rules without a test: three tests cover a gift (`RoomTypeChangeEdgeTests.java:96`), cash that waits at the desk (`:113`) and a failed card refund (`:134`). Each of the three wrong versions named above would now fail one of them, judged by reading.
- Request of a closed branch answers 500: `.../reservations/ApprovalService.java:205` has no transaction any more, and a test expects 200 with the problem `NOT_FOUND` (`:480`).
- Tests for No Show (`:161`), for blocked, closed, overdue and uncleaned rooms before check-in and in house (`:175`), for what the losing booking keeps (`:239`) and for the queries of the list (`:461`).
- The long comment line and the full class name.

**Partly closed**

- `ROOM_TAKEN` for everything: a row that only changed now answers `BOOKING_CHANGED` (`.../reservations/ReservationService.java:916`). Still open: `.../reservations/ApprovalService.java:269` also wraps the Stripe step, so a deadlock while that payment is saved would still say `ROOM_TAKEN`. Nothing is saved wrongly, the request stays open, and it is very rare. It can wait.

**Checked, no finding**

- `get` without a transaction: the role check is on the method, and the branch check comes before anything else is read. It mixes no more than before: the transaction used the database's default isolation, where every query already saw the latest saved state. A preview made from two moments cannot be approved by mistake, because the amounts are compared again under the lock. A goodwill decision works out its money again under the lock.
- Reading the request again: before the lock no transaction is open and `open-in-view` is off, so the second read goes to the database. A refusal that the first decision caused comes after its commit, so the second read sees it. Under the lock the request was first read after the lock, and every decision takes that lock.
- Assign and transfer lock the room before they read it, so a changed room does not reach the new answer there. Two guests for one room still get `ROOM_TAKEN`, from the check after the lock, the constraint or the deadlock. Spec 06 AC-17 and Spec 07 AC-24 ask for a 409, which both answers are.
- Rooms offered and refused: the same sets as before. Before check-in only booked rooms count, in house the occupied rooms too.
- `r.roomId is not null` drops no row: `reservations_approved_shape` in `V1` gives every approved booking a room. The query now names all conditions of the partial index, so the database can use it. Its plan was not measured here.
- No test was deleted, skipped or loosened. One was added.

**New, Minor**

- `src/test/java/com/esplenin/hotel_reservation/RoomTypeChangeEdgeTests.java:277`: of twenty approvals at once, the 19 that lose may get any 409. AC-13 asks for `REQUEST_CHANGED`, and since the fix that is what they should get. Fix: expect `409 REQUEST_CHANGED`.
- `docs/specs/13-approvals.md:200`: the table says of `BOOKING_CHANGED` that the booking is no longer in a state for this. It now also comes when only the room's cleaning ended, and then the next try works. With that text on the page of Part 4, a person may reject a good request. Fix: let the row say that the booking or the room changed, and to reload and try again.
