# Review, Phase 1e booking history (merged to main), 2026-12-26

**Reviewed by**: Opus 5.6 (author model not stated to the reviewer)
**Scope**: 45 files (24 backend, 21 frontend), merged commits vs the merge bases: backend `f054fa7..884e14c`, frontend `8806e25..a2f30cc`
**Verdict**: Approve with nits
**Status**: all seven findings fixed on the same day (backend PR #65, frontend PR #47), see "Fixed" at the end. The question for the owner is still open.

## Summary
Phase 1e emails a guest a link to every booking under one address, lists those bookings, and opens one of them on `/manage` with a 30-minute session. I traced the link request, the token checks, the locks, the shared wrong-link limit, the three manage endpoints and both payment page paths. I found no way for a token or a session to open another address's booking, no way past the limit of 10 with parallel requests, and no way to be charged after the page has seen that the session ended. Existing manage links take the same path as before. There are no Blockers and no Majors.

The three Minors: an older link email that is still waiting is not stopped and can arrive last with a dead link, a recorded storage limit is riskier than the tracker says, and the 30-day link can end up in the address of a page that runs Stripe's script.

Nothing was run for this review: no test, build, server or app run. Every statement comes from reading the code, the spec and the migration. `/check verify` covers the runtime part.

## Minor

### 🟡 A replaced link's waiting email is still sent, and can arrive last, `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/BookingHistoryService.java:82`
**Problem**: `requestLink` revokes the old link and queues a new email, but does not stop the old email if it is still waiting. The two other features that replace a secret do stop it: `PasswordService.java:141` and `EmailCodeService.java:82`. `architecture.md` states the same rule for the set password link.

Failing sequence:
1. The mail server is down. A guest asks for a link at 09:00. The sends at about 09:00, 09:01, 09:11 and 10:11 fail, so the next try is 24 hours later (`retry-delays: 1m, 10m, 1h, 24h`).
2. The mail server works again. At 10:30 the guest asks again. The first link is revoked, and the second email arrives and works.
3. The next day the first email is sent. It is now the newest one in the inbox, and its link is dead.
4. The guest opens it, sees "This link does not work" and asks for another link. That revokes the link that worked.

A short version needs no failure: two requests inside one 30-second poll send two emails, and only one of them works.

**Why it matters**: The guest follows the newest email, as anyone would, and it fails. No data is exposed, because the old token is revoked.
**Suggested fix**: Stop the waiting `BOOKING_HISTORY_LINK` emails of the address in the same transaction, before the new one is queued. `cancelWaitingFor` looks up by entity id, and here the entity is the token. So either look the emails up by recipient and template, or pass it the id of the link that was just revoked. `ac4_aNewRequestRevokesTheOldLink...` expects two emails and does not check the status of the first, so it needs one more assertion.

### 🟡 Unlimited sessions and the missing index are recorded apart, but together they can undo the timing protection, `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/auth/HistoryTokenService.java:63`
**Problem**: The tracker records two limits: one link can start any number of sessions, and `revokeHistory` has no index for sessions. It calls the second one "fine at today's size". Nothing limits how fast a valid link starts sessions, because only wrong links use an attempt. So one guest decides the size of the table.

Failing sequence:
1. Someone makes one booking and asks for a link.
2. A script calls `POST /history/session` with that valid link without pause. Every call inserts a `guest_tokens` row. No limit applies, and no job deletes the rows.
3. `revokeHistory` (`GuestTokenRepository.java:49`) filters on `email` and two purposes. The only index on `email` is partial and covers live `HISTORY` rows, so PostgreSQL reads the whole table.
4. That update runs only for an address that has a booking. Once it takes longer than the 500 ms floor (`history-link-min-response`), a request for an address with a booking answers later than one without.
5. The form then shows a stranger whether an address has bookings, which is what the floor exists to hide. Every real link request is slow too.

I did not measure how many rows this takes. It is probably some millions, so it needs intent and time.

**Why it matters**: The two recorded items read as housekeeping. Together they are a cheap way to fill the database and to weaken a privacy rule.
**Suggested fix**: Limit session starts per IP with the existing `RateLimitBuckets`, as start payment does. That closes the abuse without a migration. The index and the retention job can then stay where the tracker has them. If the owner accepts the risk for now, write the combined effect into the tracker entry.

### 🟡 The 30-day history link can be in the address while Stripe's script runs, `frontend/features/booking/book-form.tsx:281`
**Problem**: Spec 04 decision 4 keeps Stripe's script out of any document whose address held a private link. `/manage/payment` does this with full page loads. `/book/payment` is opened with `router.push`, so it stays in the same document. The line is older than this phase, and the Phase 1d review noted a similar path as a nit. The history link makes it matter more.

Failing sequence:
1. A guest opens `/history/bookings#token=<token>` from the email.
2. They follow "Rooms" in the header, choose a room, fill in `/book` and choose to pay by card. All of these are client navigations.
3. `/book/payment` loads Stripe.js into that same document.
4. The guest presses Back until the list shows again. The address now holds the history token while Stripe's script is running.

**Why it matters**: A manage link opens one booking. A history link lives 30 days and can start sessions that view and cancel every booking under the address. Whether Stripe's script collects the page address is not known (Spec 04 says the same), so this is a broken precaution and not a proven leak.
**Suggested fix**: Open `/book/payment` with a full page load, as `PayBalance` does for `/manage/payment`. The steps before it then live in another document. Check that Back to `/book` still keeps the typed details.

## Nits
- ⚪ `hotel-reservation/src/main/resources/i18n/email.properties:28`, the email says "If you did not ask for it, ignore this email". But when somebody else asked, the guest's earlier link has just stopped working, and this email holds the only link that works. Say that the earlier link no longer works.
- ⚪ `frontend/features/booking/manage-payment.tsx:247`, when the session ends after Stripe has confirmed the charge (`paid` is true), the page shows only "This session has ended". The text safely tells the guest to check before trying again, but the page knows the payment was accepted and could say so.
- ⚪ `hotel-reservation/src/test/java/com/esplenin/hotel_reservation/BookingHistoryTests.java:581`, `ac15_validUseTakesNoAttempt` starts its sessions through `openSession`, which uses a random IP. So the test does not show that a valid `POST /history/session` uses no attempt. The code is right, because all three calls share `ManageBookingRateLimiter.open`.
- ⚪ `hotel-reservation/src/test/java/com/esplenin/hotel_reservation/BookingHistoryLinkTests.java:367`, the comment says the later rounds also revoke a link. They only add a session. No round starts with a live link.

## Questions for the owner
- Is it accepted that a stranger can interrupt a guest? Anyone who knows the address can send 3 requests in 15 minutes from one IP. Each one ends the guest's link and every open session, also in the middle of a payment, and the guest's own request then gets 429 until the window ends. The guest does receive the new links, the manage link of each booking keeps working, and no money is lost. The spec chose this so that a guest can cut off a leaked link. It does not name this cost.

## Strengths
- Who may see a booking is decided in one query, `findIdByNumberAndGuestEmail`, with the address taken from the token and never from the request. View, cancel and payment all go through `reservationOf`, so there is no second place to forget the check.
- Every token lookup names its purpose. A manage token, a history link, a session, an email code and a privacy token cannot stand in for each other, and the tests try each of them.
- `startSession` checks the link again after it gets the lock of the address. A session can therefore not outlive a link that is replaced at the same moment. One test forces that exact order through `pg_locks`, and another runs it as a real race.
- The wrong-link rule moved into `ManageBookingRateLimiter.open`. A refused take becomes a 429, so parallel requests never get more than 10 answers of 404.
- The link request takes its limit before it reads anything, takes the IP before the address so that a blocked IP cannot use up a stranger's attempts, and waits out the floor after the transaction, with no lock or connection held.
- On the payment page a 404 from any call is written into the booking's cache entry. The check before a charge then stops, and nothing asks again after Back, a remount or more than 5 minutes away.
- `/manage#token=` keeps its behavior, and `manage-pages` and `manage-payment-pages` were not edited, so they are a fair check of AC-32.

## Test coverage
Coverage is strong, and I found no test that asserts nothing. The backend tests use a real PostgreSQL, compare the session's cancellation row by row with the manage link's (inventory, refund, audit, email), check both sides of each expiry, and count attempts exactly. The browser tests cover ten ways for a session to end and check the calls after each one.

Not covered:
- The status of the older waiting email after a second request (first Minor).
- Any limit on session starts, because there is none (second Minor).
- Stripe's script and the history link in one document (third Minor).
- The history pages against a real backend. All their browser tests mock the API, so a changed field name would pass on both sides. The tracker says this was tried by hand, and `/check verify` should cover it.

## Already recorded, checked and not repeated
Forgot password's limiter order and timing, the limiter in memory per instance, and the release of both halves together are recorded correctly in `context/progress-tracker.md`. The missing index and the unlimited sessions are recorded too, but see the second Minor.

## Reproduced (added after the review, from the `/check verify` run of 2026-12-26)
Run on a throwaway database with the merged code.

- **Waiting email**: with the mail server stopped, two requests left two waiting emails. The first one belonged to the revoked link. Once the mail server was back, both were delivered. With the first email's retry due later, it arrived last, and its link answered 404.
- **Sessions and timing**: one link started 1,000 sessions from one IP in 5.2 seconds, all accepted. The link request then took, with and without bookings: 501 and 504 ms at 1 million rows, 503 to 991 and 502 ms at 3 million, 793 to 1,088 and 503 to 510 ms at 6 million. The plan is a full table scan. At the measured speed 3 million rows take about 4 hours.
- **Stripe's script and the link**: after a card booking started from the list, Back showed the list in the same document, with the token in the address and Stripe's script loaded. None of its 77 requests held the token in the address, the referrer or a readable body.

## Fixed (2026-12-26)
The text above describes the code before these fixes.

| Finding | Fix | Checked |
| --- | --- | --- |
| Waiting email | A new link stops the waiting emails of the address in the same transaction. The send job also reads the row under a lock, so a failed send cannot bring a stopped email back | Same mail outage: one email delivered, its link works |
| Unlimited sessions | 30 session starts per IP in 15 minutes (`app.booking.history-sessions-per-ip`), then 429. The index and the retention job stay in the tracker | 100 starts from one IP: 30 accepted, 70 refused, 30 rows |
| Stripe's script and the link | In a tab that has opened `/manage` or `/history/bookings`, `/book` opens the payment page with a full page load | Same steps with the real script, before the last round of fixes: new document, no Stripe script, none of 52 requests held the token. Repeated on the final code with a stand-in script |
| Email text | It says that the link replaces any earlier booking history link | Read in the delivered email |
| Session ends after paying | The page adds "Your payment was accepted or is on its way. Do not pay again." | Browser tests, session and manage link |
| `ac15_validUseTakesNoAttempt` | Its sessions start from the IP it counts | Fails when a valid start takes an attempt |
| `ac5_requestsAtTheSameMoment...` | Rounds 2 to 5 start with a live link | Asserted in the test |

The audits of the fixes found one Medium: with the full page load, Back while the payment was still being confirmed showed the paid guest's details and a working payment button. `/book` now empties its form as soon as the confirmed page has opened, once per checkout.
