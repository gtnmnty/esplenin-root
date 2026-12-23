# Audit Report — Phase 1b Part 2 (create intent and code)

Audited folder: hotel-reservation/src/main/java/com/esplenin/hotel_reservation (the Part 2 changes: `reservations/` intent service, controller, rate limiter, cleanup job, DTOs and repositories; `auth/EmailCodeService`, `auth/GuestTokenRepository`; `billing/OutstandingBalanceService` and repository; `notifications/` outbox changes and `booking-code.html`; `availability/` booking quote; `config/AppProperties`, `config/RateLimitBuckets`; `admin/LegalDocumentService.requireCurrent`; `security/SecurityConfig`), plus `CheckoutIntentConcurrencyTests`
Date: 2026-12-23
Files reviewed: 29

## Summary

| Severity | Count |
| --- | --- |
| Critical | 0 |
| High | 0 |
| Medium | 0 |
| Low | 4 |
| **Total** | 4 |

## Critical
None found

## High
None found

## Medium
None found

## Low

### L-1 — The raw email code is stored in `email_outbox.params`, but AC-17 says "stored only as a keyed hash"

- **Category:** Data leak
- **Location:**
  - `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/auth/EmailCodeService.java` lines 83-85
  - `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/notifications/EmailOutboxService.java` lines 39-47
- **Status:** Confirmed
- **Problem:**
  - `guest_tokens` holds only the HMAC. But `issue` passes the raw code to the outbox, which saves it in plain text in `email_outbox.params` (jsonb).
  - The processor clears `params` when the email is sent, cancelled or given up (`EmailOutboxProcessor` lines 106, 136).
  - The spec's literal reading is broken: Spec 02 AC-17 says "The code is 6 digits and stored only as a keyed hash."
  - This is Low rather than Medium for three reasons. Reading it needs database access. The code is useless once its 10-minute life ends. Password-reset and invitation links already follow the same pattern (`queueSecretLink`).
- **How to fix it:**
  1. The owner decides whether AC-17 covers `guest_tokens` only (the outbox exception accepted for reset links) or every stored copy.
  2. If the outbox exception is accepted, reword AC-17 in `docs/specs/02-booking-without-card.md` along these lines: "`guest_tokens` stores only a keyed hash; the raw code sits in `email_outbox.params` until the email is sent, cancelled or given up, as for reset links." Make no code change.
  3. If it is not accepted, the email body needs the code without storing it in plain text, for example by encrypting `params` at rest. That is a design change; run `/architect` before building it.
- **Solution:** No code change until the owner decides (step 1).
- **Resolution (2026-12-23):** the owner chose step 2. AC-17 in `docs/specs/02-booking-without-card.md` now allows the raw code in `email_outbox.params` until the email is sent, replaced or given up. No code change.

### L-2 — `consume()` records a wrong guess in a `REQUIRES_NEW` transaction while the caller's transaction still holds a connection

- **Category:** Functionality
- **Location:** `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/auth/EmailCodeService.java` lines 100-120 (`consume`, `wrongGuess`), line 56
- **Status:** Confirmed (2026-12-23) by `EmailCodePoolTests`. With a pool of 2 and both callers holding a connection, both failing `consume` calls got `CannotCreateTransactionException` ("HikariPool-1 - Connection is not available, request timed out after 2001ms (total=2, active=2, idle=0, waiting=0)") instead of a code error. Part 3 doesn't call `consume` yet.
- **Problem:**
  - `consume` joins the caller's transaction, which holds one pool connection. When the guarded update matches no row, `wrongGuess` runs `ownTransaction` (`PROPAGATION_REQUIRES_NEW`), which needs a second connection.
  - The pool has 10 connections (`application.yaml` line 15). If 10 or more failing `consume` calls run at once, each holds one connection and waits for another. They block until Hikari's connection timeout and then fail.
  - If Part 3 calls `verify()` (no transaction) first, as the Javadoc says, only race losers reach this branch, which makes the scenario unlikely.
  - The `REQUIRES_NEW` exists for a good reason: a wrong guess must survive the caller's rollback, or `consume` alone would allow unlimited guesses. So the fix is about how Part 3 calls it, not about removing it.
- **How to fix it:**
  1. In Part 3, call `codes.verify(intentId, code)` before opening the creation transaction, and call `consume` only inside it. Keep that order as a rule in the Part 3 code.
  2. Make `EmailCodePoolTests` pass. It fails today, so `./mvnw.cmd verify` is red until the fix lands.
- **Solution:** No change in Part 2. The Part 3 call order (step 1) is the fix.
- **Resolution (2026-12-23):** fixed in Part 2 instead.
  - `verify` returns a `VerifiedCode`. It is a nested final class with a private constructor, holding the intent id and hash, so only `verify` can make one.
  - `consume(VerifiedCode)` records no guess. On a miss it throws `CODE_EXPIRED` without opening a `REQUIRES_NEW` transaction, so it never needs a second connection. Wrong guesses are still counted, because no code reaches `consume` without passing `verify`, which counts them.
  - `EmailCodePoolTests` passes: both callers hold a connection and get `CODE_EXPIRED` at once. `./mvnw.cmd clean verify` passes, 413 of 413.

### L-3 — A request refused by the IP limit still uses up one of the email's create tokens

- **Category:** Functionality
- **Location:** `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/CheckoutIntentRateLimiter.java` lines 24-27
- **Status:** Confirmed
- **Problem:**
  - `tryAcquire` takes the email token first and then the IP token. When the IP bucket refuses, the email token is already spent.
  - Example: on shared hotel Wi-Fi that reached 10 creates in 15 minutes, a guest who retries 3 times also locks their own email for 15 minutes, even after the IP frees up. Without this, the guest could book as soon as the IP had room again.
  - Taking the IP token first moves the waste to the IP side. That is the better trade-off: an email-limited request has the same client behind it, and the IP limit is the larger one meant for abuse.
- **How to fix it:**
  1. Check the IP bucket first, then the email bucket.
  2. Run the AC-16 tests in `CheckoutIntentTests`; both limits must still answer 429 with `Retry-After`.
- **Solution:**

  Before:
  ```java
  Duration tryAcquire(String ipAddress, String email) {
      Duration wait = byEmail.take(email);
      return wait.isZero() ? byIp.take(ipAddress) : wait;
  }
  ```
  After:
  ```java
  // IP first: an IP refusal must not cost the guest one of their email's tries.
  Duration tryAcquire(String ipAddress, String email) {
      Duration wait = byIp.take(ipAddress);
      return wait.isZero() ? byEmail.take(email) : wait;
  }
  ```
- **Resolution (2026-12-23):** applied as the After block. No test needed changing: the AC-16 tests use a separate email or IP each, and `CheckoutIntentTests` passes 52 of 52. `./mvnw.cmd clean verify` passes, 413 of 413.

### L-4 — `CheckoutIntentConcurrencyTests` commits legal rows that cannot be deleted into a shared test context

- **Category:** Maintainability
- **Location:** `hotel-reservation/src/test/java/com/esplenin/hotel_reservation/CheckoutIntentConcurrencyTests.java` lines 45-53, 78-84, 185-190
- **Status:** Confirmed
- **Problem:**
  - The class commits real `legal_document_versions` and branch rows, which can never be deleted. Each run uses `effective_from = START + n minutes` to stay current.
  - Its Spring context, and so its Postgres container (a `@Bean` in `TestcontainersConfiguration`), is cached and shared with other classes that use the same configuration.
  - Any later class in that context that moves the clock past these times will find them as the current legal versions. Its own legal ids then fail with `LEGAL_VERSION_CHANGED`, which makes test failures depend on the order classes run in.
- **How to fix it:**
  1. Close the context after this class, so its committed rows never reach a later class: add `@DirtiesContext(classMode = DirtiesContext.ClassMode.AFTER_CLASS)`.
  2. Run `./mvnw.cmd verify` to confirm nothing else depended on the shared context.
- **Solution:**

  Before:
  ```java
  @Import({TestcontainersConfiguration.class, MutableClockConfiguration.class})
  @SpringBootTest
  class CheckoutIntentConcurrencyTests {
  ```
  After:
  ```java
  // Commits rows that cannot be deleted, so its database must not be reused by later classes.
  @Import({TestcontainersConfiguration.class, MutableClockConfiguration.class})
  @SpringBootTest
  @DirtiesContext(classMode = DirtiesContext.ClassMode.AFTER_CLASS)
  class CheckoutIntentConcurrencyTests {
  ```
  Import `org.springframework.test.annotation.DirtiesContext`.
- **Resolution (2026-12-23):** applied as the After block, with the import. `CheckoutIntentConcurrencyTests` passes 2 of 2, and no other class depended on the shared context: `./mvnw.cmd clean verify` passes, 413 of 413.

## Top Priorities
1. L-1 — It breaks the literal reading of ratified AC-17, so the owner must decide before Part 2 is marked done.
2. L-2 — Part 3 must call `verify` before `consume`, or the pool can run out under concurrent submits.
3. L-3 — A one-line swap stops IP refusals from locking out the guest's email.
4. L-4 — It stops test results from depending on class order.
