# Review, feature/6-checkout-verify, 2026-12-24

**Reviewed by**: Opus 5.5 (author on Sonnet)
**Scope**: 29 files (17 modified, 12 new), branch vs origin/main (all uncommitted on the branch)
**Verdict**: Approve with nits

## Summary
Part 3 of Spec 02 adds verify, status and the one-time manage-link claim. The booking transaction takes a per-email advisory lock, reads the intent again under the lock, uses up the code, checks the rules again, claims the nights with one guarded update per night in date order, and creates the reservation at the frozen quote. A clash on the reservation number reruns the whole transaction, up to 5 times. The concurrency design is correct: OSIV is off, so the reload really re-reads the row, and under READ COMMITTED the reload runs after the lock is held, so it sees what the previous holder committed. The race tests exercise AC-27, AC-28 and AC-33 with real commits. No blockers or majors. The findings are edge cases (expiry is not checked again under the lock, the lock wait has no timeout), a raw-token-at-rest point to record, and small test gaps.

## Minor

### 🟡 Intent expiry is not checked again inside the booking transaction, `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/CheckoutIntentService.java:250`
**Problem**: `verify` calls `requireNotExpired` once, before the rate limit and the code check. `book()` reloads the intent under the lock but checks only for `COMPLETED`. A verify that waited on the email lock, or ran a number-clash retry, can therefore book an intent that expired in the meantime. If the hourly cleanup deletes that intent between the reload and the commit, the versioned `UPDATE` of the intent hits 0 rows, Hibernate throws a stale-state exception, and the guest gets a 500 instead of 410 `CHECKOUT_EXPIRED`.
**Why it matters**: The window is small, but AC-19 promises 410 at 24 hours, and the frozen price is only meant to hold for the intent's life.
**Suggested fix**: In `book()`, call `requireNotExpired(intent)` right after the reload and the `COMPLETED` check.

### 🟡 The verify transaction can wait without limit on its locks, `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/repositories/ReservationRepository.java:20`
**Problem**: `pg_advisory_xact_lock(1, hashtext(email))` and the per-night row locks taken by `claimNight` have no `lock_timeout` or statement timeout. Nothing in `application.yaml` sets one, and the `TransactionTemplate` has no timeout. Each waiting verify keeps a pooled connection; the pool has 10.
**Why it matters**: The pool cannot deadlock: nothing in `book()` opens a second connection (all helpers are `MANDATORY`). But if one transaction is slow (a slow disk, or a stuck SMTP-free path later on), every verify for the same email or the same last room queues behind it, each holding a connection. Many such requests (a sold-out night, a retry storm) can drain the pool for the whole API.
**Suggested fix**: Give the booking `TransactionTemplate` a timeout, or run `SET LOCAL lock_timeout` (a few seconds) at the start of `book()`. Map the timeout to a retryable 409 or 503.

### 🟡 The raw manage token is stored in `email_outbox.params` until the email is sent, `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/ReservationService.java:122`
**Problem**: AC-35 says manage tokens are "stored only as hashes". The emailed link, with its raw token, sits in `email_outbox.params` until the email is `SENT` or `FAILED`. With SMTP down (AC-34), that can last for every retry. AC-17 records the owner's exception for the code and reset links (2026-12-23), but neither AC-35 nor the tracker records one for the manage link, which is valid for up to 31 days after check-out.
**Why it matters**: A database read (a backup, a support query) during an outage reveals working booking links. The behavior is reasonable and matches the outbox design, but the spec says otherwise.
**Suggested fix**: Add the same note as AC-17 to AC-35 (spec, `test-cases.md`) and to the Part 3 choices in the tracker, with the owner's approval. No code change is needed.

### 🟡 The twin-request fallback and the guest-count recheck have no deterministic test, `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/CheckoutIntentService.java:187`
**Problem**: The `CODE_EXPIRED` then `COMPLETED` branch, where a double click that lost the race answers 204, runs only when the timing happens to fit. `twoVerifiesOfOneIntentAtOnceBookItOnce` may take the "completed at first read" path or the "completed under the lock" path instead, so this branch can break while the suite stays green most of the time. No test lowers `max_guests` between the two steps to cover the `TOO_MANY_GUESTS` recheck that `checkStay` now does at verify.
**Why it matters**: Both are branching logic added by this change (see the review guide's test adequacy bar).
**Suggested fix**: Add one test that verifies the code, commits, then calls `verify` again with a `VerifiedCode` that is already consumed (or uses a spy so the first `find` returns `OPEN`), and expects 204 with one reservation. Add one test that lowers `room_types.max_guests` before verify and expects 400 `TOO_MANY_GUESTS` with the code still live.

## Nits
- ⚪ `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/auth/ManageTokenService.java:52`, `Duration.toDays()` drops any part of a day without warning (`36h` becomes 1 day). A `Period`, or a whole-day int setting, fits a "days of grace" value better.
- ⚪ `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/admin/MarketingConsentService.java:38`, the regex `[0-9a-fA-F:.]+` lets hex-only host names such as `cafe` reach `InetAddress.getByName`, which then does a DNS lookup. This is harmless today, because `getRemoteAddr()` always returns a literal.
- ⚪ `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/CheckoutIntentService.java:270`, `branches.requireActive` runs twice per booking (once in `checkStay`, once in `requireGuestRules`).
- ⚪ `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/CheckoutIntentService.java:163`, a new-code request that reads `OPEN` just before a verify commits still emails a code for a completed intent. Harmless (verify answers 204), but it can confuse the guest.
- ⚪ `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/CheckoutIntentService.java:203`, after 5 clashes the guest gets a generic 500 with no log line saying why. A warning log there would make the case easy to find.
- ⚪ `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/audit/AuditService.java:46`, `recordGuest` is a copy of `recordSystem` except for the actor type. A private helper would remove the copy.
- ⚪ `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/ReservationNumbers.java:17`, the class is public only for a test in the root package. The test could live in the `reservations` package instead.
- ⚪ `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/CheckoutIntentRateLimiter.java:10`, the class comment breaks its line in the middle of a sentence ("shortcut: per").

## Strengths
- The lock, then reload, then consume, then recheck order is correct and well reasoned. The code is consumed inside the booking transaction, so any refusal or number-clash rollback leaves it live (AC-25), and the per-email lock key space (two-int form) cannot collide with the one-int code-issue lock.
- Guarded SQL stays the source of truth: `claimNight` (`booked_rooms < total_rooms`) runs per night in date order, and the claim `UPDATE ... where claimed_at is null and status = COMPLETED` decides the one-time link. No application-level check replaces either.
- Feature boundaries hold. `reservations` reaches `availability`, `auth`, `admin`, `audit` and `notifications` only through their services, the new repositories stay in their own feature, and every cross-feature write is `MANDATORY`, so it joins the booking transaction.
- The reservation is built from the frozen intent and its stored quote (nights and tax lines), never from a new price (AC-22 is tested by changing both the price and the tax rate).
- The tests are strong: real-commit races for the last room, for one email with two intents, for a double verify and for four claims at once; a forced number clash through a spy, including the fifth attempt giving up with nothing booked and the code still live; the Manila-date number; a log-capture check for tokens.

## Test coverage
`CheckoutVerifyTests` (26 tests) covers AC-21 to AC-35 against Postgres with real commits, including the concurrency cases (AC-27, AC-28, AC-33) and the retry path of AC-30. Gaps: the twin `CODE_EXPIRED` fallback is only covered when a race happens to take that path, the `TOO_MANY_GUESTS` recheck at verify is untested, and no test covers an intent expiring while its verify waits on the lock (the first Minor). Choices the tracker records where the spec is silent: 404 for the status of an expired open intent matches AC-32, and 204 for the losing twin of a double click is consistent with AC-31. The two dates-and-limits refactors (`requireGuestRules`, `checkStay`) keep step 1's order, and the Part 2 tests still pass.
