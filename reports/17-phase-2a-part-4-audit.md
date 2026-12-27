# Audit Report — Phase 2a Part 4

Audited folder: hotel-reservation (branch `feature/34-no-show-job`, uncommitted, against `origin/main`)
Date: 2026-12-27
Files reviewed: 13 changed files, plus the services, SQL and tests they call. I read `AppPropertiesTests` and `JwtServiceTests` as diffs only.
Status: both fixed on the same day. The text below describes the code before the fixes.

## Summary

| Severity | Count |
| --- | --- |
| Critical | 0 |
| High | 0 |
| Medium | 0 |
| Low | 2 |
| **Total** | 2 |

## Critical
None found

## High
None found

## Medium
None found

## Low

### L-1 — The new job is a third one that can hold up all emails on the single scheduler thread

- **Category:** Functionality
- **Location:** `src/main/java/com/esplenin/hotel_reservation/reservations/OverdueBookingJob.java` lines 17-22; `src/main/java/com/esplenin/hotel_reservation/reservations/ReservationService.java` lines 71 and 290-315; `src/main/resources/application.yaml` lines 1-51 (no `spring.task.scheduling` setting)
- **Status:** Confirmed by reading the code; not measured
- **Problem:** All jobs share Spring's default single scheduler thread.
  - **Cause:** A run stops starting bookings after 1 minute. The call already running can then take about another minute when Stripe hangs: 5 s connect plus 15 s read, times 3 tries. One run can therefore hold the thread for about 2 minutes. A large backlog holds it for 1 minute even when Stripe is healthy.
  - **Effect:** The refund job and the open payment job have the same limits. In a Stripe outage the three can run back to back, so an email can wait about 6 minutes. Booking codes and reset links last 10 minutes.
  - **Severity:** `context/progress-tracker.md` line 277 already records this for the other two jobs as Low and not done. I kept it Low because emails are late, not lost, and it needs Stripe to hang.
- **How to fix it:**
  1. Give the scheduler one thread per job. There are six jobs now.
  2. Update the tracker line to include this job.

  The jobs are safe in parallel: each has its own ShedLock lock, and closing, settling and refunding all recheck the row under a database lock.
- **Solution:**

  Before:
  ```yaml
      messages:
          basename: i18n/email
          fallback-to-system-locale: false
  ```
  After:
  ```yaml
      messages:
          basename: i18n/email
          fallback-to-system-locale: false

      task:
          scheduling:
              pool:
                  # One thread per job, so a slow Stripe call never holds up the emails
                  size: 6
  ```

### L-2 — Two safeguards can be removed without a test reliably failing

- **Category:** Maintainability
- **Location:**
  - (a) `src/main/java/com/esplenin/hotel_reservation/reservations/ReservationService.java` line 461, tested in `src/test/java/com/esplenin/hotel_reservation/OverdueBookingTests.java` lines 271-301
  - (b) `src/test/java/com/esplenin/hotel_reservation/InventoryJobTests.java` lines 31-33
- **Status:** Confirmed by reading the code; I did not run a mutated build
- **Problem:**
  - **(a) Pending date check under the lock.** `CUTOFF_MOVED` covers a changed date for Approved bookings only. For Pending bookings the tests change only the status. If the `today(...).isAfter(checkInDate)` check were deleted, the query alone would keep every test green. Nothing changes dates today. From 2e on, this check is what stops the job from cancelling and refunding a booking rescheduled at that moment.
  - **(b) Start delay.** The test checks for no `overdue-bookings` lock once, right after the inventory rows appear. Without the delay, the overdue job would be queued on the same thread and could run just after that check. The test could then still pass.
- **How to fix it:**
  1. Add a `PENDING,DATE_MOVED` case. Move both dates by one day, so the totals trigger still accepts the row.
  2. Make the start-delay check hold for a few seconds.
- **Solution:**

  `OverdueBookingTests`, before:
  ```java
  @CsvSource({"APPROVED,CHECKED_IN", "APPROVED,CUTOFF_MOVED", "APPROVED,CANCELLED", "PENDING,ASSIGNED",
          "PENDING,CANCELLED"})
  ...
                  case "ASSIGNED" -> approve(id, own.roomId());
  ...
              case "ASSIGNED", "CHECKED_IN", "CUTOFF_MOVED" -> "APPROVED";
  ```
  After:
  ```java
  @CsvSource({"APPROVED,CHECKED_IN", "APPROVED,CUTOFF_MOVED", "APPROVED,CANCELLED", "PENDING,ASSIGNED",
          "PENDING,DATE_MOVED", "PENDING,CANCELLED"})
  ...
                  case "ASSIGNED" -> approve(id, own.roomId());
                  case "DATE_MOVED" -> jdbc.update("update reservations set check_in_date = check_in_date + 1,"
                          + " check_out_date = check_out_date + 1 where id = ?", id);
  ...
              case "ASSIGNED", "CHECKED_IN", "CUTOFF_MOVED" -> "APPROVED";
              case "DATE_MOVED" -> "PENDING";
  ```

  `InventoryJobTests`, before:
  ```java
  assertThat(jdbc.queryForObject("select count(*) from shedlock where name = 'overdue-bookings'",
          Integer.class)).isZero();
  ```
  After:
  ```java
  Awaitility.await().during(Duration.ofSeconds(3)).atMost(Duration.ofSeconds(10)).untilAsserted(
          () -> assertThat(jdbc.queryForObject(
                  "select count(*) from shedlock where name = 'overdue-bookings'", Integer.class)).isZero());
  ```

## Top Priorities
1. L-1 — A Stripe outage can delay booking codes and reset links by several minutes; one setting fixes it.
2. L-2 — Add the Pending date case before 2e makes date changes possible.

## Checked, no finding

**Closing the wrong booking**
- The status, check-in, cutoff or date is checked before Stripe and again under `findAndLock` in a new transaction. A booking checked in, assigned, released or cancelled meanwhile is left alone.
- The `check_in_date <= today in UTC` prefilter is exact up to UTC+14, and UTC-12 is only later. The Java and SQL cutoffs agree, also across clock changes. V1 locks a branch's timezone once it has bookings.

**Bookings never reached**
- `stayed` moves each read past the failing rows, and every loop ends.
- `reservations_approved_shape` rules out an Approved row with no cutoff.
- `BranchService.get` and both queries include closed branches.
- The No Show phase can use up the minute, but it makes progress, so the Pending phase is only delayed.

**Closing, refunding or emailing twice**
- The row lock and status check prevent it, even if the ShedLock lock expires mid-run. `refundAll` counts waiting refunds, `check_refund` caps the total, and the email dedupe key is unique.
- Guest cancel, desk actions, balance payments and the webhook all take the same reservation lock.

**Decision 8**
- No transaction is open during a Stripe call. If Stripe does not answer, the booking still closes and `OpenPaymentJob` settles the payment later, with the right refund reason.

**The reworked `Closing`**
- Guest cancel, staff cancel and staff No Show keep the same code, refund reason, notice, email, audit entry and early No Show refusal.

**Seed command, settings, indexes, logs**
- The seed command exits from its runner, well before the 1-minute delay.
- Zero or negative interval, delay and batch values stop startup.
- Both queries match the conditions of their partial indexes.
- Logs hold ids and class names only, and `logServerErrorDetail` is off.

**Not checked:** I ran no build, test or `EXPLAIN`, so the index use comes from reading the SQL.

Critical 0, High 0, Medium 0, Low 2. None marked Unconfirmed.
