# Review, feature/34-no-show-job, 2026-12-27

**Reviewed by**: Opus 5.6 (author: Sonnet)
**Scope**: 13 files (10 changed, 3 new), `hotel-reservation` working tree vs `origin/main`, nothing committed
**Verdict**: Approve with nits

## Summary
Phase 2a Part 4 adds the job that marks overdue Approved bookings as No Show and cancels overdue Pending ones, with the expiry email and one scheduler thread per job (Spec 06 AC-25 to AC-28). I traced the four criteria through the code, the V1 constraints and the tests, and all four are met. I found no Blocker and no Major. The one Minor is the wording of the new guest email, which contradicts an earlier email when a room was assigned and then released. The `Closing` rework that the Part 3 review asked for is done and settled.

Nothing was run for this review: no build, test or server. Every statement comes from reading the code and the migration. Both findings of `reports/17-phase-2a-part-4-audit.md` are fixed and are not repeated here.

## Minor

### 🟡 The expiry email denies a confirmation the guest already received, `hotel-reservation/src/main/resources/i18n/email.properties:34`
**Problem**: The text says "The hotel did not confirm your booking in time". `EXPIRED` covers every booking that is Pending when its check-in date ends, and that includes one that was approved and then released.

Failing sequence:
1. A receptionist assigns a room. The guest gets "The hotel has confirmed your booking" (line 28).
2. Before the check-in date ends, the room is released, for example because of a leak. AC-19 allows this, and decision 4 says the guest gets no email about it.
3. No other room is assigned. The check-in date ends and the job closes the booking.
4. The guest reads that the hotel did not confirm the booking in time.

**Why it matters**: The two emails contradict each other, and the second one is false. It is the only explanation the guest gets for losing the room. The refund, the record and the staff notice are right.
**Suggested fix**: Use a reason that is true in both cases, for example "The hotel could not assign you a room in time, so your booking is cancelled." Change the expected text in `OverdueBookingTests` line 159, and the comment above `RESERVATION_EXPIRED` in `EmailTemplate`. No logic changes.

## Nits
- ⚪ `reservations/OverdueBookingJob.java:21`, no test connects the job to its work. `OverdueBookingTests` calls the service directly, and `CheckoutIntentCleanupJobTests` only looks for the lock. With an empty `run()` body every test would still pass and no booking would ever be closed. `OpenPaymentJob` has the same gap.
- ⚪ `reservations/ReservationService.java:246`, the refund reason of a closed booking is now decided in two places: in `Closing` and again here for a late payment. The Javadoc of `Closing` says that no new kind can leave anything out, but a `BRANCH_CLOSED` closing would still get `CANCELLED` here, where the schema asks for `BRANCH_CLOSED`. Nothing closes a branch yet, so a short note in the Javadoc is enough.
- ⚪ `templates/email/reservation-expired.html:7`, the three payment lines are now copied in three templates. A shared fragment would keep them the same.
- ⚪ `CheckoutIntentCleanupJobTests.java:23`, the class now tests the locks of four jobs and the scheduler. A name such as `ScheduledJobTests` would say so.

## Acceptance criteria

| AC | Result | Where it is decided |
| --- | --- | --- |
| AC-25 | Met | `findNoShowDue` and `requireClosable` both use the cutoff stored at approval, inclusive at 00:00. The audit row is `SYSTEM` with `auto: true` |
| AC-26 | Met | `findExpiredPending` works the moment out in SQL, and `requireClosable` checks it again in Java with the branch timezone. The payment option plays no part |
| AC-27 | Met | The shared `close`: nights from today on, `refundAll`, one notice, one email. `checked_in_at` is checked in the query, before Stripe and under the lock |
| AC-28 | Met | `closeOverdue` catches per booking. The row lock and the second status check decide between two runs, with ShedLock in front |

**Decision 8** holds: no transaction is open while Stripe is asked. For that reason the queries do not use the `FOR UPDATE SKIP LOCKED` that schema section 7 shows. A lock held from the read would have to stay open during the Stripe call. Reading without a lock and checking again under it gives the same result.

The known limits of the spec still apply: until 2b, every Approved booking ends as a No Show, and the first run on a dev database closes all old test bookings.

## Is the second Minor of the Part 3 review settled?
Yes, each of its points:

| Asked for | Now |
| --- | --- |
| Refund reason | `Closing` carries it; an expired booking gets `PENDING_EXPIRED` |
| Notice | `RESERVATION_AUTO_CANCELLED`, from `Closing` |
| Email | Its own template, from `Closing` |
| A guard that accepts only Pending | `requireClosable` refuses an Approved booking and a date that has not ended. The `PENDING,ASSIGNED` test covers the race the review described |
| Late payment | `completeBalancePayment` refunds with `PENDING_EXPIRED`, tested in the "no answer" case |

Guest cancel, staff cancel and staff No Show keep the values they had. The first Minor of that review, a release after the check-in date, is closed too: `release` now refuses it, as the owner decided.

## What the scheduler pool of 6 changes

**Other jobs**
- They no longer wait for each other. A Stripe call that hangs in one job no longer delays booking codes and reset links.
- No job overlaps itself: each has a fixed delay and its own ShedLock lock.
- Five of the six jobs now start at the same moment as the app. The overdue job waits one minute.
- I looked for a lock circle between jobs that can now run together and found none. A closing locks the reservation, then its nights in date order, then the payment. The inventory job takes nights in the same date order and never locks a reservation. The refund and email jobs do not lock a reservation either.
- The test counts the scheduled tasks, so a seventh job without a seventh thread fails it.

**Database connections**
- The jobs can now hold up to 6 of the 10 connections at once, where it was 1. At the worst moment 4 are left for requests.
- No job holds one while it waits for Stripe or the mail server, so these moments are short. The longest is the inventory job, one transaction per branch once a day.
- No job needs a second connection while it holds one, so the jobs cannot block the pool, even with a smaller pool size.
- The number of connections to the database does not grow, because the pool size is still the limit.

## Strengths
- The time tests are strict. Eight cases check the second before and the exact moment, from UTC+14 to UTC-11 and on both sides of clock changes, and `snapshot()` proves that nothing at all changed before it.
- The race tests put the change exactly between the read and the lock, by making it inside the Stripe call. The test with two runs makes both meet there for each booking.
- A booking that keeps failing cannot block the ones behind it. The test uses 101 failing bookings with a batch of 100, so it really needs the second read.
- `Closing` now holds everything that differs between the ways to close, and three `isNoShow()` choices are gone.

## Test coverage
Good. Breaking any of these would fail a test: the cutoff or its boundary, the UTC date filter, the check under the lock, the catch per booking, the paging past failing bookings, the one-minute limit, the refund reason, the notice recipients, the audit entry, the start delay or the pool size.

What the tests do not protect:
- The link between the job and the service, see the first nit.
- The approve, release and expire sequence of the Minor.
- That the one-minute limit is shared by both halves of a run. The test covers the Pending half only.

Still to do for the unit, outside this diff:
- `context/progress-tracker.md` line 277 still says that the jobs share one thread and that the fix is not done.
- `context/test-cases.md` lists TC-026-02 and TC-034-03 to TC-034-05 as not written, although this change has tests for them. For TC-034-06, two runs at once are tested without ShedLock, not two app instances.

## Fixed (2026-12-27)
The text above describes the code before these fixes.

| Finding | Fix | Checked |
| --- | --- | --- |
| Expiry email denies a confirmation | The text is now "The hotel could not assign you a room in time, so your booking is cancelled." It is true for a released booking too | `OverdueBookingTests`. No test runs approve, release and expire in a row |
| No test connects the job to its work | New `ReservationJobTests` for the overdue job and the open payment job | `ReservationJobTests` |
| Refund reason decided in two places | `Closing.refundReason` decides it for the closing and for a late payment, and covers every cancellation code | `OverdueBookingTests`, the "no answer" cases |
| Payment lines in three templates | One shared fragment, `email/payment-lines.html` | The email texts in `DeskActionTests`, `OverdueBookingTests` and `CancelBookingTests` |
| Class name `CheckoutIntentCleanupJobTests` | Name kept. A comment says that the class covers the scheduling of every job |  |

After the fixes: 1003 of 1003 backend tests on the branch, and CI passed on PR #71. The check in the running app then found two more points, fixed in the same PR: closing emails held up booking codes, and a guest with a disputed payment was told that nothing was charged. After those: 1006 of 1006.
