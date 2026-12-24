# Audit Report — Phase 1b Part 4 (manage view)

Audited folder: hotel-reservation/ (the uncommitted Part 4 changes on `feature/6-manage-view`, base `origin/main`: `reservations/` manage controller, service, rate limiter, DTOs, mapper and the night and tax line queries; `auth/ManageTokenService`, `auth/GuestTokenRepository`; `branches/BranchService.name`; `rooms/RoomTypeService.names` and `RoomTypeNames`; `config/AppProperties`, `config/RateLimitBuckets`; `security/SecurityConfig`; `application.yaml`), plus `ManageBookingTests`, `AppPropertiesTests` and `JwtServiceTests`
Date: 2026-12-24
Files reviewed: 37 (20 changed or new, read in full; 17 more followed from them: tokens, guest token entity and schema, exception handler, reservation entities and creation, the sibling checkout controller and limiter, the cookie filter, the id generator)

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

### L-1 — No test checks that the manage answer is sent with `Cache-Control: no-store`

- **Category:** Data leak
- **Location:**
  - `hotel-reservation/src/test/java/com/esplenin/hotel_reservation/ManageBookingTests.java` lines 126-150 (`tc012_01_aValidTokenReturnsExactlyTheAgreedFieldsOfItsBooking`)
  - `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/security/SecurityConfig.java` lines 93-100 (the headers block; it does not name cache control)
- **Status:** Confirmed that no test and no line of project code sets or checks the header. The header itself is a Spring Security default (`HeadersConfigurer` turns its cache control writer on unless it is disabled); this was read in the library source, not seen in a running answer.
- **Problem:**
  - `GET /api/v1/manage/booking` has the same URL for every guest. The token travels in the `X-Manage-Token` header. A cache that stores answers by URL would give one guest's booking to the next caller, with or without a token.
  - Today this cannot happen: Spring Security adds `Cache-Control: no-cache, no-store, max-age=0, must-revalidate` to every answer. But that is a library default. Nothing in the project says the manage answer depends on it, and `BackendBaseTests` checks CSP, HSTS, nosniff, Referrer-Policy and frame options, not cache control.
  - The architecture plans a cache at NGINX ("static/public cache", `context/architecture.md` line 18). If someone later tunes the headers, for example to let the public room lists be cached, this endpoint loses its protection without a failing test.
  - This is Low, not Medium, because the header is sent today and no cache sits in front of the API yet.
- **How to fix it:**
  1. Add one check to the AC-36 test, so the build fails if the header ever goes.
  2. Run `.\mvnw.cmd test -Dtest=ManageBookingTests`.
- **Solution:**

  Before:
  ```java
  String body = open(booked.token(), ip).andExpect(status().isOk())
          .andExpect(content().json("""
  ```
  After:
  ```java
  String body = open(booked.token(), ip).andExpect(status().isOk())
          // Private data on a URL every guest shares: no cache may keep it.
          .andExpect(header().string(HttpHeaders.CACHE_CONTROL, containsString("no-store")))
          .andExpect(content().json("""
  ```
  Add `import static org.hamcrest.Matchers.containsString;`. `header` and `HttpHeaders` are already imported. Not run: this audit is read only.
- **Resolution (2026-12-24):** fixed as above; the test passes.

### L-2 — A token header with a control byte gets 400, not the shared 404 that AC-37 asks for

- **Category:** Functionality
- **Location:**
  - `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/ManageBookingController.java` lines 19-24
  - `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/exceptions/GlobalExceptionHandler.java` lines 80-84 (older code)
  - `hotel-reservation/src/test/java/com/esplenin/hotel_reservation/ManageBookingTests.java` lines 167-203 (no case for it)
- **Status:** Unconfirmed — read in the code, not run (the audit may not start the app or the test containers). Spring Security's firewall refuses a header value with a control character (`StrictHttpFirewall`, pattern `[\p{IsAssigned}&&[^\p{IsControl}]]*`), and bytes 0x80 to 0x9F become such characters. The handler above turns that refusal into 400 `BAD_REQUEST`.
- **Problem:**
  - AC-37 says a malformed token "returns the same 404". For this one kind of malformed value the answer is 400, the service is never reached, and no attempt is counted.
  - It leaks nothing: a real token is base64url text, so such a value can never be a valid link, and the 400 is the same whatever bookings exist. It also costs no database query.
  - The tracker's Part 4 entry already lists this as an accepted Low, but does not say who accepted it, and the AC text was not changed. So the spec and the code disagree by one edge case.
  - This is Low because nothing can be learned or gained from it.
- **How to fix it:**
  1. The owner decides: keep the 400 for values the firewall refuses, or make every malformed value a 404.
  2. If the 400 stays (the simple choice), reword AC-37 in `docs/specs/02-booking-without-card/index.md`, for example: "... returns the same 404. A header value the firewall refuses (control characters) gets 400 and is not counted." Make no code change.
  3. If the 404 is wanted, the firewall rule for header values would have to be loosened for the whole API. That is a security setting; run `/architect` before changing it.
- **Solution:** No code change until the owner decides (step 1).
- **Correction (2026-12-24):** step 3 is wrong. The 404 would not need a looser firewall: the controller could catch `RequestRejectedException` for this one header.
- **Resolution (2026-12-24):** the owner chose step 2, keep the 400. AC-37 and AC-39 in Spec 02 now say so. No code change. Confirmed by a new test, `tc012_06_aTokenHeaderWithAControlCharacterIs400AndNeverCounts`.

### L-3 — The manage view reads its rows in six separate transactions

- **Category:** Functionality
- **Location:** `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/ManageBookingService.java` lines 43-55
- **Status:** Confirmed
- **Problem:**
  - `view` has no transaction (line 43 says why: a blocked request must not take a database connection). After the block check, each call opens its own: the token, the reservation, the branch name, the room type and theme names, the nights, the tax lines. That is six transactions and seven queries, each taking a connection from the pool of 10 in turn.
  - Nothing is wrong in 1b. A reservation, its nights, its tax lines and its token are written in one transaction (`ReservationService.createOnline`), and no code changes them afterwards.
  - It becomes a real fault when a later part changes nights or totals (staff date changes). A view could then read the reservation row before the change and the night rows after it, and show price lines that do not add up to the subtotal.
  - The tracker's Part 4 entry notes this ("look at it again when staff can change dates"). One point to add for that day: a plain transaction around the reads is not enough. Postgres runs `READ COMMITTED` by default, where every statement sees its own state of the data. One state for all the reads needs `REPEATABLE READ`, or one query.
  - This is Low because no wrong answer is possible today.
- **How to fix it:**
  1. Make no change for 1b.
  2. When the first feature that updates these rows is designed, read them in one read-only `REPEATABLE READ` transaction that starts after the block check (a `TransactionTemplate`, as `auth/EmailCodeService` line 55 builds one).
  3. Before that, check that the isolation setting works through the Neon pooled connection the app uses. This cannot be seen from the code.
- **Solution:** No code change now. The fix belongs to the part that first edits a reservation's nights or totals.

### L-4 — Two unused imports in `ManageBookingTests`

- **Category:** Readability
- **Location:** `hotel-reservation/src/test/java/com/esplenin/hotel_reservation/ManageBookingTests.java` lines 4-5
- **Status:** Confirmed
- **Problem:** `CHECK_IN_TIME` and `CHECK_OUT_TIME` are imported and never used in the file.
- **How to fix it:**
  1. Delete the two lines.
- **Solution:**

  Before:
  ```java
  import static com.esplenin.hotel_reservation.TestEntities.CHECK_IN;
  import static com.esplenin.hotel_reservation.TestEntities.CHECK_IN_TIME;
  import static com.esplenin.hotel_reservation.TestEntities.CHECK_OUT_TIME;
  import static com.esplenin.hotel_reservation.TestEntities.NIGHTLY_RATE;
  ```
  After:
  ```java
  import static com.esplenin.hotel_reservation.TestEntities.CHECK_IN;
  import static com.esplenin.hotel_reservation.TestEntities.NIGHTLY_RATE;
  ```
- **Resolution (2026-12-24):** fixed.

## Top Priorities
1. L-1 — One test line keeps a private answer on a shared URL out of every cache, before NGINX is set up.
2. L-2 — AC-37 and the code differ by one edge case; the owner should settle the wording before Part 4 is marked done.
3. L-3 — No change now, but the part that first edits a reservation's nights must read them in one `REPEATABLE READ` transaction.
4. L-4 — Two lines to delete.
