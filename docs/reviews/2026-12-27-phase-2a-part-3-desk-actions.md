# Review, feature/27-assign-room, 2026-12-27

**Reviewed by**: Opus 5.6 (author: Sonnet)
**Scope**: 31 files (21 changed, 10 new), `hotel-reservation` working tree vs `origin/main`, nothing committed
**Verdict**: Approve with nits

## Summary
Phase 2a Part 3 lets the desk assign and release a room, cancel a booking, mark a No Show and repeat a failed card refund (Spec 06 AC-14 to AC-24, AC-38 and AC-39). Guest cancel, staff cancel and No Show now share one closing path. I traced every criterion through the code, the V1 constraints and the tests, and all thirteen are met. I found no Blocker and no Major. The two Minors are a release after the check-in date that leads to a dead end (a question for the owner) and a closing path that would close an expired Pending booking with the wrong refund reason and notice once Part 4 uses it.

Nothing was run for this review: no build, test or server. Every statement comes from reading the code and the migration. The one finding of `reports/15-phase-2a-part-3-audit.md` is fixed and is not repeated here.

## Minor

### 🟡 A room released after the check-in date can never be assigned again, `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/DeskActionService.java:95`
**Problem**: `release` checks the status and the check-in, not the date. `requireAssignable` (line 195) does check the date, so the way back is closed.

Failing sequence:
1. A booking has check-in date 1 December and is Approved. The guest does not arrive.
2. On 2 December at 00:05 branch time a receptionist releases the room, for example because of a leak. The answer is 200 and the booking is Pending.
3. The room list and Assign now answer 409 `CHECK_IN_DATE_PASSED`. No Show answers 409 `BOOKING_CHANGED`, because it needs an Approved booking.
4. Only a cancellation remains. With Part 4 the job ends the booking as `PENDING_EXPIRED`, although it was approved and the guest was a no-show.

**Why it matters**: The money is right either way, but the record is wrong and staff cannot undo the step. Until Part 4 runs there is no time limit on it; after Part 4 it is about 15 minutes per booking.
**Suggested fix**: Ask the owner. AC-19 names only a reason, an Approved booking and no check-in, so the code follows the spec, and `ac19_releaseNeedsAReasonAndWorksAfterTheCheckInDate` fixes this behavior on purpose. If the owner does not want it, refuse the release with `CHECK_IN_DATE_PASSED` once the date has ended, and change AC-19 and that test.

### 🟡 The closing path treats everything that is not a No Show as a normal cancellation, `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/ReservationService.java:337`
**Problem**: What a closing means is decided by separate `isNoShow()` checks: the guard (line 395), the refund reason (337), the email (352) and the notice (358). `Closing` already accepts `PENDING_EXPIRED`, but each of these falls back to the normal cancellation. Nothing calls it that way today, so this is not a bug in Part 3.

Failing sequence, once Part 4 calls `close(id, new Closing(CANCELLED, PENDING_EXPIRED, null, null))`:
1. It compiles and closes the booking.
2. The refund is stored with reason `CANCELLED`; schema section 7 asks for `PENDING_EXPIRED`.
3. The branch gets `BOOKING_CANCELLED`; Spec 06 decision 2 and the schema ask for `RESERVATION_AUTO_CANCELLED`.
4. The guard also accepts an Approved booking. If an assignment that started at 23:59:59 commits just after the job has read the booking as Pending, the job cancels the approved booking as expired.

**Why it matters**: The mistake is silent. No existing test would fail.
**Suggested fix**: Let `Closing` carry the refund reason, the notice type and the email template next to the status and the code, so a new kind of closing cannot be made without them. Part 4 can do this as its first step. See "Can Part 4 use the closing path?" below.

## Nits
- ⚪ `rooms/RoomService.java:49`, room numbers are sorted as text, so in a building with ten floors room 1001 comes before 901. Sorting by length and then by text would put them in order.
- ⚪ `payments/PaymentService.java:148` and `:290`, the rule "waiting and succeeded refunds count as returned" is written twice. One small helper would keep `repeatable` and `refundAll` the same.
- ⚪ `reservations/DeskActionService.java:129`, the audit entry of a repeated refund is written here, with its own copies of `"REFUND_ISSUED"` and `"PAYMENT"`. Every other refund entry is written in `PaymentService`.
- ⚪ `reservations/DeskActionService.java:84`, no code skips the room lock today, so this catch cannot be reached and has no test. It is a fair backstop; the comment could say so.
- ⚪ `reservations/dto/StaffReservationDetails.java:13`, `branchId`, the refund `id` and `canRepeat` are new in the response, but AC-6 does not name them. Add them to the spec. The parameter list also has a line break left over after `guestFullName`.

## Acceptance criteria

| AC | Result | Where it is decided |
| --- | --- | --- |
| AC-14 | Met | `RoomRepository.findUnblocked` (type, branch, active, block), `BranchService.activeBuildingNames`, `ReservationRepository.findTakenRoomIds`. All use half-open date ranges, like the exclusion constraint |
| AC-15 | Met | `DeskActionService.assign`. The cutoff is the start of the next day in the branch, also tested across clock changes |
| AC-16 | Met | One code, `ROOM_NOT_ASSIGNABLE`, for every unusable room; `ROOM_TAKEN` for a taken one |
| AC-17 | Met | Lock on the room, then the check, with `no_double_assignment` behind it |
| AC-18 | Met | `requireAssignable`, asked again under the lock |
| AC-19 | Met | `release` and `queueApproval`; see the first Minor |
| AC-20 | Met | `Closing.byDesk`. The note stays on the reservation row only |
| AC-21 | Met | `requireClosable` and `Closing.noShow` |
| AC-22 | Met | `refundAll` saves every refund as `PENDING`; `RefundJob` picks only Stripe ones |
| AC-23 | Met | `close` calls Stripe with no transaction open and handles paid, cancelled and no answer |
| AC-24 | Met | No `DELETE` mapping, and the database trigger refuses one |
| AC-38 | Met | `PaymentService.repeatRefund`, after `RefundService.recordIfStripeHasIt` |
| AC-39 | Met | Reservation lock and payment lock, with the unique `idempotency_key` behind them |

Two choices go slightly beyond the text and are right. A failed goodwill refund is refused, because it needs its approval again. A refund whose amount was already returned by a later one is refused, because the payment cannot give it twice.

## Can Part 4 use the closing path?
Yes, from a job in the `reservations` package. Nothing in `close` reads the signed-in user: the role and branch checks are in `DeskActionService`. A null employee is handled in the audit entry (`SYSTEM`, `auto: true`), in the notice (nobody is left out) and in `cancelled_by_id`. Each booking gets its own transaction. A second instance that arrives late gets a 409 under the lock and writes nothing.

- **No Show by the job**: `Closing.noShow(null)` works as it is. The guard only asks that the check-in date has started, so the job's own query must select by the cutoff.
- **Expired Pending**: the second Minor lists what is missing: refund reason, notice, email and a guard that accepts only a Pending booking whose date has ended.
- **Late payment**: `completeBalancePayment` (line 227) refunds a payment that arrives after the closing with reason `CANCELLED`, also when the code is `PENDING_EXPIRED`.
- A refused closing is thrown as an `ApiException`, so the job must catch per booking for AC-28.

## Strengths
- One closing path for guest, desk and No Show, with the guard asked before Stripe and again under the lock. A refused action never closes a checked-in guest's payment, and a test proves it.
- The race tests force the real case. `ac17_aHitOnTheExclusionConstraintIs409` holds an uncommitted write, checks that the request waits at its own update, and only then commits.
- `snapshot()` compares every row of every table after a refusal, so "nothing changes" is really tested. The commit failure test covers all four actions.
- Refund again asks Stripe first when the failed row has no Stripe id, outside any transaction, and writes nothing when Stripe does not answer.

## Test coverage
Good. All four roles, signed out, no CSRF token, foreign branch, wrong states, date limits in three time zones, exact audit entries, notices, emails, refund rows and both concurrency criteria are covered. Breaking a status check, a date check, a refund reason, the notice recipients or the approval email's check for a repeat would fail a test.

What the tests do not protect:
- Removing `rooms.lock` (`DeskActionService.java:145`) would very likely fail no test, because the constraint gives the same 409. I did not run that change. The outcome for staff is the same, so this is no risk today.
- The `SYSTEM` branch of `recordClosing` (`ReservationService.java:380`) has no caller and no test until Part 4.

Still to do for the unit, outside this diff: `context/test-cases.md` lists TC-026-01, TC-027-01 to TC-027-05, TC-034-01 and TC-034-02 as not written, although this change has tests for them.

## Fixed (2026-12-27)
The text above describes the code before these fixes.

| Finding | Fix | Checked |
| --- | --- | --- |
| Release after the check-in date | The owner decided on the same day: release is refused with 409 `CHECK_IN_DATE_PASSED` once the check-in date has ended in the branch. AC-19 and decision 4 of the spec say so | `DeskActionTests`: allowed at 23:59, refused at 00:00, and No Show still works then |
| Closing path treats everything as a cancellation | Done in Part 4 (PR #71): `Closing` carries the notice and the email, decides the refund reason, and an expired booking has its own guard | `OverdueBookingTests`, and the review of Part 4 |
| Room order | Sorted by length, then by text, so 901 comes before 1001 | `DeskActionTests` |
| "Counts as returned" written twice | One helper, `returnsMoney`, serves both | `RepeatRefundTests`, `CancelBookingTests` |
| Audit entry of a repeated refund | Not changed. It stays in `DeskActionService` |  |
| Catch that cannot be reached | The comment now says that it is only a backstop |  |
| New fields not in AC-6, line break | AC-6 names the branch id, the refund id and the repeat flag. The line break after `guestFullName` is gone |  |

After the fixes: CI passed on PR #69. The check in the running app was made before the release limit was built, so that limit rests on its tests.
