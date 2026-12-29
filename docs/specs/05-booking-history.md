# Spec 05 — Booking history (Phase 1e)

Status: Implemented. Changed by Spec 08 (2026-12-28): asking for a link ends nothing, and a link opens the history only with a 6 digit code sent by email. This replaces AC-4, the list with a link alone, and the assumption that a new link ends sessions
Scope items: 13 (also the history parts of TC-006-03 and TC-012-04, and schema section 7 "Guest access without accounts" rule 2)
Date: 2026-12-26

This is the last of five Phase 1 parts: 1a search and price, 1b booking without a card, 1c card payment, 1d cancel and pay balance, 1e booking history.

## What we are building

A guest types an email address on `/history`. If reservations exist under that address, the server emails a private link that is valid for 30 days. The link opens `/history/bookings`, a paged list of every booking under that address. Open on a row starts a 30-minute history session and shows that booking on the existing `/manage` page, where the guest can view it, cancel it and pay the balance.

Four parts, each on its own branch:

1. Link request and email (backend)
2. List, session and manage access (backend)
3. `/history` and `/history/bookings` (frontend)
4. `/manage` with a session (frontend)

## Language we agreed on

- **History link**: the emailed link that carries a `HISTORY` token. It is tied to one email address, valid 30 days from sending, can be used many times, and a new request revokes the old one (schema table 36, S08). It only lists bookings; it never acts on one.
- **Bookings under that email**: every reservation whose `guest_email` equals the address: every branch, every status (Pending, Approved, Cancelled, No Show), online and staff-entered alike, however old, including stays whose own manage link has expired.
- **History session**: a `HISTORY_SESSION` token created when the guest presses Open. The schema ties it to the email, not to one reservation, so each request also names the booking. It is a database token sent in a header, not a cookie session.
- **Open**: start a history session, then show that booking on `/manage` with the same rights as a manage link. It does not create a `MANAGE` token.
- **History-link request**: the public `POST` behind the `/history` form. It takes only an email, gives the same answer for every address, and has its own rate limit (S03).

## Decisions made

All by the owner on 2026-12-26, in the `/architect` session.

- **Second way into the manage endpoints**: `GET /manage/booking`, `POST /manage/booking/cancel` and `POST /manage/booking/payment` accept `X-History-Session` plus `X-Booking-Number` in place of `X-Manage-Token`. The server checks that the session is live and that the booking's `guest_email` equals the session's email. Reason: cancel, payment and the view stay written once in `ManageBookingService`; only the "who is asking" step gets a second branch. The reservation number is already on the guest's screen, and alone it still opens nothing.
- **Fragment link**: the emailed link is `/history/bookings#token=<token>`, a static page that reads the fragment in the browser and sends the token in the `X-History-Token` header. `/history/[token]` is deleted. Reason: a path reaches the frontend host on every page load and would put raw tokens in its request logs (the reason Spec 02 gave for `/manage#token=`). This departs from S04 page 8. A separate page is used, not `/history#token=`, because the form sits in the auth shell and the list in the guest shell.
- **No email to an address with no bookings**: the answer and its timing are the same either way, because the email goes through the outbox. Reason: the form must not mail any address a stranger types. Forgot password works the same way.
- **Values S08 does not give**: 3 link requests per email and 5 per IP in 15 minutes (the forgot-password numbers); a history session lasts 30 minutes from the moment it is created and use does not extend it; wrong history links and wrong sessions count in the existing 10 wrong links per IP in 15 minutes, shared with wrong manage links; 30 session starts per IP in 15 minutes, with a good link or not (added on 2026-12-26 after the review, value chosen in the build). Reason for a fixed session: a sliding one needs a write on every request and can be kept alive forever by a stolen tab.
- **List content**: the email address is not returned (the manage view returns no guest details either, Spec 02 AC-36). Order: check-in date, newest first, then creation time, newest first. Paging: `page` and `size`, default 20, maximum 50.
- **One answer for every dead link**: an unknown, expired, revoked or other-purpose token gets the same 404, as manage links do. So no page text names a number of days; only the email does, from the setting. This closes the tracker note about the hard-coded "30 days".

## Where every value comes from

| Value the feature needs | Source | Status |
| --- | --- | --- |
| Email address | Form input, trimmed and lower-cased | Decided |
| Whether a link is sent | `reservations.guest_email` has at least one row | Decided |
| Link lifetime, 30 days | S08; new setting `app.booking.history-link-ttl` | Decided |
| Session lifetime, 30 minutes | Owner 2026-12-26; new setting `app.booking.history-session-ttl` | Decided |
| Request limits, 3 per email and 5 per IP in 15 minutes | Owner 2026-12-26; new settings `app.booking.history-links-per-email` and `history-links-per-ip`, existing `rate-limit-window` | Decided |
| Session-start limit, 30 per IP in 15 minutes | Review fix 2026-12-26; new setting `app.booking.history-sessions-per-ip`, existing `rate-limit-window` | Decided |
| Shortest answer time of an allowed link request, 500 ms | Chosen in the build, so the time does not show whether bookings exist; new setting `app.booking.history-link-min-response` | Decided |
| Wrong-link limit, 10 per IP in 15 minutes | Existing `app.booking.wrong-manage-links-per-ip` | Decided |
| Link token and session token | `Tokens.newToken()`; only the SHA-256 is stored, in `guest_tokens` | Decided |
| Link address in the email | `app.frontend-url` + `/history/bookings#token=` | Decided |
| Row: reservation number, check-in, check-out, status, total, currency | The `reservations` row | Decided |
| Row: branch name, room type names | `BranchService`, `RoomTypeService.names` | Decided |
| Page size 20, maximum 50 | Owner 2026-12-26; constants, as in `RoomTypeController` | Decided |
| The booking after Open | Existing `ManageBookingResponse` | Decided |
| Language of the email | `guest_locale` of the address's newest reservation | Assumed |

## Acceptance criteria

### Part 1: link request (backend)

- AC-1: `POST /api/v1/history/link` with an address that has a reservation answers 202 with no body, stores one `HISTORY` token for the lower-cased address as SHA-256 only, expiring exactly 30 days later, and queues one `BOOKING_HISTORY_LINK` email to that address only, with the link `<frontend>/history/bookings#token=<raw>`.
- AC-2: An address with no reservation gets the same 202; no token and no email exist afterwards. Upper case and outer spaces still match.
- AC-3: An empty, malformed or over-254-character email answers 400 and stores nothing.
- AC-4: A second request for the same address revokes the first link and every live history session of that address in the same transaction. The old link answers 404, and one live `HISTORY` row remains. The first link's email is stopped if it is still waiting.
- AC-5: Two requests at the same moment for one address both answer 202, leave exactly one live link and cause no 500.
- AC-6: The 4th request for one email in 15 minutes answers 429 with `Retry-After`, from any IP, with or without bookings. The 6th from one IP does the same across emails. A refused request stores and sends nothing, and requests work again after the window.
- AC-7: The raw token is in no log and no response. The outbox holds it only until the email is sent.
- AC-8: The email states the number of days from the setting.
- AC-9: The endpoint works with Redis stopped, and answers the same for every staff role and for nobody signed in.

### Part 2: list, session and manage access (backend)

- AC-10: `GET /api/v1/history/bookings` with a live `X-History-Token` lists that address's reservations: every branch and status, staff-entered ones, and ones whose manage link has expired. No reservation of another address appears.
- AC-11: Each item has exactly `reservationNumber`, `branchName`, `roomTypeNames`, `checkIn`, `checkOut`, `status`, `totalMinor` and `currency`. The answer is a `PageResponse` and holds no email, name, phone, id, payment data or token.
- AC-12: Items come newest check-in first, then newest created. `size` defaults to 20; over 50 or under 1 answers 400.
- AC-13: Names of an inactive branch or room type still show, and the total is the reservation's own. From Spec 09 on it includes the charges that count (owner, 2026-12-29).
- AC-14: A missing, empty, malformed, unknown, revoked or other-purpose token (a manage token, a history session) gets the same 404. The link works one second before its expiry and is 404 at it.
- AC-15: Wrong history links and wrong sessions count with wrong manage links: after 10 from one IP in 15 minutes every such request is 429 with `Retry-After`, valid ones too. A valid link uses no attempt, and parallel wrong links never get more than 10 answers of 404.
- AC-16: `POST /api/v1/history/session` with a live history token answers 200 with `{token}` and stores a `HISTORY_SESSION` for the same email, hash only, expiring 30 minutes later. A wrong token is handled as in AC-14. After 30 starts from one IP in 15 minutes, good or wrong, the next is 429 with `Retry-After` and stores nothing; the list and the manage calls do not count.
- AC-17: With `X-History-Session` and `X-Booking-Number` of a booking under that email, `GET /manage/booking`, `POST /manage/booking/cancel` and `POST /manage/booking/payment` answer and act exactly as with that booking's manage token, including the refunds, the cancellation email and the `GUEST` audit row.
- AC-18: A session with a booking number of another address, an unknown or missing number, an expired or revoked session, a history token sent as a session, or a session sent as a manage token or a history token gets the same 404 and uses one wrong-link attempt. A reservation number alone still opens nothing.
- AC-19: A session works one second before 30 minutes and is 404 at it. Using it does not move the expiry.
- AC-20: When `X-Manage-Token` is present it alone decides; the session headers are ignored.
- AC-21: Neither token reaches the logs for valid, wrong or blocked requests. Both endpoints work with Redis stopped and answer the same for every staff role and for nobody signed in.

### Part 3: `/history` and `/history/bookings` (frontend)

- AC-22: The `/history` form sends the address and then shows one message for every address: if bookings exist under it, a link is on its way. "Not available yet" is gone.
- AC-23: An invalid address makes no call. The button is off while sending. A 429 shows how long to wait; a failed request shows an error and can be sent again.
- AC-24: `/history/bookings#token=<token>` shows the list from the answer only. The token is in the fragment and the `X-History-Token` header, never in a request URL, a body or the page title. The page is `noindex` with `no-referrer`.
- AC-25: No token or a malformed one shows the dead-link state without a call. A 404 shows the same state with "Request a new link" to `/history` and is not repeated by itself. A 429 and a failed request each have their own state. No text names a number of days.
- AC-26: An address whose list is empty shows the empty state. Previous and Next show when there is more than one page.
- AC-27: Open calls the session endpoint and goes to `/manage#session=<token>&booking=<number>`. A refused Open shows its state and stays on the list. Back returns to the list.
- AC-28: `/history/[token]` answers 404 and `features/history/sample-data.ts` is deleted. Every new text of Parts 3 and 4 exists in each locale folder under `frontend/messages/` (English only today; translations come in Phase 5).

### Part 4: `/manage` with a session (frontend)

- AC-29: `/manage#session=<token>&booking=<number>` shows the booking. Its calls send the two session headers and no `X-Manage-Token`, with neither value in a URL or a body.
- AC-30: Cancel and Pay balance work from a session. `/manage/payment` keeps the pair in the tab's storage only.
- AC-31: A 404 on a session shows "this session has ended" with a link to `/history`, and is not repeated by itself.
- AC-32: A `/manage#token=` link behaves as before; the existing manage and payment browser tests pass unchanged.

## Assumptions

- A new link also revokes the address's live history sessions. It is the guest's only way to cut off a leaked link.
- The email is written in the `guest_locale` of the address's newest reservation.
- Requesting a link, listing and opening write no audit row, because no reservation changes. Actions through a session are audited as they are through a manage link.
- One link may have any number of live sessions; only their expiry and the limit on starts per IP (AC-16) hold them back.
- The request limiter is in memory per instance, like forgot password. Move it to Redis before running more than one API instance.
- The two new public POSTs follow the CSRF handling of the checkout POSTs. Not checked while planning.

## Open decisions

- Expired and revoked `guest_tokens` rows are deleted only by the data retention job, which is in no phase yet (see Before production in the tracker). The owner picks the phase.

## How to build it

1. Part 1, backend, branch `feature/13-history-link`: the new settings in `AppProperties.Booking` and `application.yaml`; `HistoryTokenService` in `auth/` (issue under an advisory lock, revoke, resolve); the request limiter; `BookingHistoryController` and its service in `reservations/`; the `BOOKING_HISTORY_LINK` template; the `SecurityConfig` permit. Tests for AC-1 to AC-9.
2. Part 2, backend, branch `feature/13-history-list`: the list query and its DTO; the session endpoint; the second branch in `ManageBookingService.reservationOf`, sharing the wrong-link limiter. Tests for AC-10 to AC-21.
3. Part 3, frontend, branch `feature/13-history-pages`: wire `EmailForm`; the new `/history/bookings` page and the `features/history/` API; delete the path route and the sample data; messages in English; `e2e/history-pages.spec.ts` with mocked calls.
4. Part 4, frontend, branch `feature/13-manage-session`: one credential type in `manage-api.ts`, `ManageView` and `manage-payment.tsx`; the session-ended state; extend the manage browser tests.
5. Update `context/test-cases.md` (TC-013-01, TC-013-02, TC-006-03, TC-012-04) and `context/progress-tracker.md` after each part.

Merge the backend parts before the frontend parts that call them.
