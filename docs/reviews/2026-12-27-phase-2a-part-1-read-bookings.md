# Review, feature/23-desk-reservations, 2026-12-27

**Reviewed by**: Sonnet 5.6 (author: Opus 5.6 for most of the change, Sonnet for the last small fixes, so those fixes were not reviewed by a different model)
**Scope**: 20 files (8 changed, 12 new), `hotel-reservation` working tree vs `origin/main`, nothing committed
**Verdict**: Approve with nits
**Status**: all findings fixed on the same day except the first Minor, which needs the owner, see "Fixed" at the end

## Summary
Phase 2a Part 1 gives the desk a search, a details view and a summary of the bookings of one branch, and leaves rooms in closed buildings out of the inventory (Spec 06 AC-1 to AC-7 and AC-41, plus the building name the owner added to AC-5 and AC-6). I traced branch checks for every role, the money fields against the guest's manage page, the wildcard escaping, the sort and paging, the inventory count and the new 404 of `BranchService.get`. I found no Blocker and no Major. The three Minors are a window in which a night that is already overbooked can be sold again, a cross-package entity use in a query, and a paging test that does not prove the tie breaker.

Nothing was run for this review: no build, test or server. Every statement comes from reading the code and the migration.

## Minor

### 🟡 A cancelled night that was overbooked because of a closed building can be sold again, `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/rooms/repositories/RoomRepository.java:19`
**Problem**: The count now drops when a building closes. `InventoryService.correct` (`availability/InventoryService.java:70`) then holds `total_rooms` at `booked_rooms`. A cancellation lowers only `booked_rooms` (`availability/repositories/InventoryRepository.java:55`), and `total_rooms` stays high until the next job run. The job runs every 24 hours (`application.yaml:136`).

Failing sequence:
1. A room type has 5 rooms and 4 bookings on a night. A building with 2 of the rooms closes.
2. The job sets `total_rooms` to 4, because only 3 rooms remain.
3. One booking is cancelled. The night now has 3 bookings and `total_rooms` 4.
4. Search offers the night and `claimNight` sells it, although all 3 open rooms are already promised.

The same delay applies when a building closes: its rooms stay on sale until the job runs.

**Why it matters**: A guest can pay for a room the desk cannot assign, which decision 10 of the spec wants to stop. The mechanism is older than this change (a retired room behaves the same way) and AC-41 says "as today", so it does not block. No screen or endpoint closes a building yet.
**Suggested fix**: Ask the owner whether the window is accepted. If so, record it in `context/progress-tracker.md`, so that the feature which closes a building also corrects the inventory at that moment. If not, make the release of a night lower `total_rooms` to the real count.

### 🟡 The rooms repository queries the `Building` entity of the branches package, `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/rooms/repositories/RoomRepository.java:34`
**Problem**: `findPlaces` joins `Building`. `context/architecture.md:46` gives `buildings` to `branches` and says other packages reach it only through that owner's service. `RepositoryAccessTests` does not see it, because a name inside a JPQL string is not an import.
**Why it matters**: A change to the `Building` entity can break a query in another package, and only at startup.
**Suggested fix**: Return the building id from `rooms` and get the names through a `branches` service. The join by table name in `countPerNight` (line 19) is what the spec asks for, so keep that one.

### 🟡 The paging test can pass without the tie breaker, `hotel-reservation/src/test/java/com/esplenin/hotel_reservation/StaffReservationTests.java` (`ac4_pagesNeverOverlapAndTheSizeIsLimited`)
**Problem**: The 21 rows share the check-in date and the creation time, but the test only checks that the pages have no duplicate and no gap. With `"id"` removed from `LATEST_FIRST` (`StaffReservationService.java:53`), PostgreSQL would very likely still return such a small table in one consistent order. I did not run that change.
**Why it matters**: "Paging is stable" (AC-4) is not protected.
**Suggested fix**: Assert the exact order across the three pages: the ids sorted descending by their text form, which is how PostgreSQL orders UUIDs.

## Nits
- ⚪ `reservations/dto/StaffReservationSearchRequest.java:31`, `trim()` keeps the ideographic space U+3000 that a Japanese or Chinese keyboard types; `strip()` removes it.
- ⚪ `StaffReservationTests.java` (`ac7_...`), the booking of the other branch is only Pending, so the test does not show that another branch's Approved arrival is left out. The derived query name does limit it.

## Strengths
- One rule for the branch (`CurrentStaff.requestedBranch`) serves search and summary, and `get` checks the branch of the row itself. Another branch answers exactly like an unknown id.
- Paid, payment status, balance and price lines come from the same code as the guest's manage page, and the test compares the two answers for six money states.
- The `!` escape covers `!`, `%` and `_`, a backslash stays an ordinary character, and every value is a bound parameter. The search text travels in the body, its `toString` hides it, and validation errors do not echo it.
- The strict JSON comparisons fail on any extra field, so an internal id or a Stripe reference cannot slip in unnoticed.
- `BranchService.get` now answers 404 for an unknown id. Its older callers (`BookingHistoryService`, `ManageBookingService`, `ReservationService`) pass ids held by a foreign key, so they behave as before.

## Test coverage
Good for AC-1 to AC-7 and AC-41: signed out, all four roles with a real session, foreign branch per role, wildcards, date limits, page limits, exact response fields, money equality, midnight in the branch timezone and both closed building statuses. The gaps are the two test points above. No test covers a cancellation on an overbooked night.

## Fixed (2026-12-27)
The text above describes the code before these fixes. Sonnet wrote them and Opus read them.

| Finding | Fix | Checked |
| --- | --- | --- |
| Overbooked night sold again | Not changed. Nothing in the app closes a building, retires a room or blocks one yet, so it cannot happen today. Recorded in the tracker's Open Questions for the feature that does | |
| `Building` in the rooms repository | `RoomService` asks `BranchService.buildingNames`; the join is gone | `StaffReservationTests` |
| Paging test | It asserts the exact order across the pages | Fails when `"id"` is removed from the sort |
| `trim()` | `strip()` | Search with U+3000 around the name, also in the running app |
| Arrivals of another branch | The other branch has an Approved arrival on the same day | `StaffReservationTests`, also in the running app |

After the fixes: 841 of 841 backend tests, and 77 of 77 checks in the running app.
