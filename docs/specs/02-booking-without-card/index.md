# Spec 02 — Booking Without a Card (Phase 1b)

Status: Ratified
Scope items: 6, 7, 9, 10, 12, 11 (confirmation email only)
Date: 2026-12-20
Revised: 2026-12-24 (Part 4 confirmed: AC-35, AC-36, AC-37 and AC-39 changed, AC-48 added; AC-37 and AC-39 reworded for refused header values)

## What we are building

A guest on `/book` enters their details, accepts the three legal documents, chooses pay after checkout and confirms their email with a 6-digit code. The server then claims the nights, creates a `PENDING` reservation at the price the guest saw, and emails a private link. The confirmation page hands that link out once and redirects to `/manage/[token]`, which shows the booking (view only). The legal text moves to the backend, with a hash the app checks at startup. Card options stay "not available yet" until 1c.

This is the second of five Phase 1 parts: 1a search and price, 1b booking without a card, 1c card payment, 1d cancel and pay balance, 1e booking history.

## Language we agreed on

- **Phase 1b**: only pay after checkout ends in a reservation. "Pay in full" and "Down payment" stay "not available yet" on `/book` until 1c. With the demo data, Manila can be booked and Kyoto cannot (pay after checkout is off there).
- **Checkout intent**: the saved guest details plus the frozen price. It is not a reservation and holds no room. The room is claimed only when the email code is accepted.
- **Active unpaid reservation**: a `PENDING` or `APPROVED` reservation of that email with net paid 0, counted across all branches, checked-in stays included. Until 1c no payment exists, so every such reservation counts.
- **Legal documents**: three documents. The database holds one row per version (version, effective date, hash, URL). The text is in backend files. The current version is the newest row whose `effective_from` is not in the future, in English only for now.
- **Manage page in 1b**: view only. Cancel and pay balance come in 1d; invoice, change history and review come later.
- **Wrong link**: a request whose manage token matches no live `MANAGE` token: missing, empty, malformed, unknown, expired, revoked, or a token of another purpose.
- **Price breakdown** (manage page): the reservation's own copied rows (`reservation_nights`, `reservation_tax_lines`), never a fresh quote.
- **Step 1, step 2**: step 1 is creating the intent (the `/book` submit). Step 2 is verifying the code.

## Decisions made

### Flow and endpoints

All endpoints are public, under `/api/v1`, and state-changing ones need the CSRF token.

| Step | Endpoint | What it does |
| --- | --- | --- |
| 1 | `POST /checkout-intents` (with `Idempotency-Key`) | Runs the checks, saves the intent with the frozen price, emails the code, returns only the intent id |
| 2 | `POST /checkout-intents/{id}/code` | Sends a new code and revokes the old one |
| 3 | `POST /checkout-intents/{id}/verify` | Correct code: re-checks the rules, claims the nights, creates the reservation, queues the confirmation email. Returns no booking data and no token |
| 4 | `GET /checkout-intents/{id}` | Returns only `OPEN` or `COMPLETED` |
| 4 | `POST /checkout-intents/{id}/manage-link` | Hands out a raw manage token once (`claimed_at`) |
| | `GET /manage/booking` (token in the `X-Manage-Token` header) | Returns the booking for a valid manage token |
| | `GET /legal-documents`, `GET /legal-documents/{type}` | Current versions; one document with its text |

- **One hand-off path**: pay after checkout and cards (1c) both end at the status and claim endpoints. 1c only adds the webhook in place of step 3.
- **The claim is a `POST`**, separate from the status `GET`, so a browser prefetch or a retry cannot spend the one-time link.
- **`verify` never returns the token**: the endpoint that accepts code guesses does not also hand out access.

### Legal documents

- **Text in the backend**: one JSON file per version and language (`legal/<type>/<version>.<locale>.json`), holding sections with a heading, paragraphs and an optional table. Reason: the text, its stored copy and its hash stay in one repo, and old versions stay readable.
- **Startup check**: the app refuses to start if a version row has no file or the file's SHA-256 differs from `content_hash`.
- **Rows**: the demo seed (dev and staging only) loads versions `0.1` (a draft) and `1.0` (the owner's text) of each document, and `1.0` is the one served. Production gets rows only after the owner approves the text and the Before production gates in the tracker close, through a later migration or the Phase 4 publish page. Reason: rows can never be edited or deleted.
- **Proof of acceptance**: the booking request sends the three version ids the page showed. The server never fills in whatever is current, because the guest might not have seen it.
- **Version change between step 1 and step 2**: the reservation copies the intent's ids, with no recheck. The guest accepted at `terms_accepted_at`.
- **`url` column**: the path only, for example `/legal/terms`. There is no page for old versions.
- **No current version yet** (production before the owner's text is loaded): the links stay, and `/legal/[doc]` for a known document shows its tabs and a "not published yet" notice with a link to Privacy requests, not a 404. An unknown slug is still a 404. Reason: the footer and `/book` links must not lead to a not-found page.

### Checks

- **Balance and limit checks run at submit**, not on email entry as S04 page 4 says. Reason: an email-entry endpoint lets anyone learn cheaply that a stranger owes money or holds bookings. At submit, each probe needs a full valid form behind the rate limit.
- **Order at step 1**, first problem only: input, stay rules, availability, payment option, outstanding balance, unpaid limit, legal versions.
- **Frozen price**: the reservation uses the intent's price, even if prices or taxes changed after step 1.
- **Re-check at step 2**: the code is checked first. Then stay dates, branch open and room type active, pay after checkout still on, outstanding balance and unpaid limit are checked again, and the nights are claimed. A rule refusal leaves the code valid.
- **Pay after checkout turned off between the steps**: refused. Reason: one rule, every condition is checked at the moment the reservation is created.
- **Per-email lock at step 2**: a Postgres advisory lock on the email's hash, inside the verify transaction, so two verifies at once cannot both pass the unpaid limit.
- **Idempotency**: the same `Idempotency-Key` and email return the first intent and send no second code.

### Error codes

| Code | Status | When |
| --- | --- | --- |
| `VALIDATION_FAILED` | 400 | Missing or invalid input |
| Spec 01 stay codes | 400 | `STAY_DATES_INVALID`, `CHECK_IN_PAST`, `CHECK_IN_TOO_FAR`, `STAY_TOO_LONG`, `TOO_MANY_GUESTS` |
| `CODE_INVALID` | 400 | Wrong code, guesses left |
| `CODE_EXPIRED` | 400 | Code older than 10 minutes, revoked, or none live |
| `ROOM_UNAVAILABLE` | 409 | A night is full, at step 1 or step 2 |
| `PAYMENT_OPTION_NOT_OFFERED` | 409 | The branch does not offer the option; card options until 1c |
| `OUTSTANDING_BALANCE` | 409 | The email has an open outstanding balance at any branch |
| `UNPAID_LIMIT_REACHED` | 409 | The email has 2 active unpaid reservations |
| `LEGAL_VERSION_CHANGED` | 409 | A version id is missing, not current or of the wrong type |
| `IDEMPOTENCY_KEY_REUSED` | 409 | The key was used with another email |
| `LINK_ALREADY_CLAIMED` | 409 | Second claim |
| `CHECKOUT_NOT_COMPLETED` | 409 | Claim on an open intent |
| `CHECKOUT_EXPIRED` | 410 | New code or verify on an intent older than 24 hours |
| `TOO_MANY_REQUESTS` | 429 | A rate limit or the code request cap, with `Retry-After` |
| `BOOKING_UNAVAILABLE` | 503 | No current legal version exists |

An unknown intent, room type or manage token returns 404.

### Rate limits

All windows are 15 minutes. Bucket4j in memory, per instance, as for sign-in. Values live in `app.booking.*`.

| Endpoint | Limit | Counted by |
| --- | --- | --- |
| Create intent | 3 | Email |
| Create intent | 10 | IP |
| New code | Database cap only: 3 codes per intent, the first included | Intent |
| Verify | 10 | IP and email together |
| Manage booking | 10 wrong links | IP |
| Status and claim | None | |

- **New code has no IP limit**: the create limits already bound how many intents exist, and the database cap answers 429.
- **Manage page counts only wrong links**: a guest with a real link is never blocked, even on shared hotel Wi-Fi. While an IP is blocked, valid links from it are refused too.
- **Manage data loads from the browser through `/api/*`**, so the backend sees each guest's own IP.
- **How wrong links are counted** (owner, 2026-12-24): the block is checked first, without using an attempt. Then the token is looked up, and only a wrong link uses an attempt.
- **Refused header values** (owner, 2026-12-24): a token header with control characters is refused with 400 `BAD_REQUEST` by the server or Spring's firewall, before the block check and the lookup. It is not a wrong link and uses no attempt. Reason: a real token never holds such characters, and the answer reveals nothing.

### Reservation number

`<branch code>-<booking date yyMMdd, branch timezone>-<4 random characters>`, for example `MNL-261220-7K3Q`. The characters come from `SecureRandom` and an alphabet without `0 O 1 I L`. A clash on `UNIQUE (reservation_number)` is retried, up to 5 times. The number is not a secret and opens nothing by itself.

### Intent lifetime

- **Expiry**: 24 hours after creation (`expires_at`). The `EXPIRED` status is not written in 1b; `expires_at` decides.
- **Cleanup job**: hourly, under ShedLock. It deletes intents completed more than 1 hour ago or created more than 24 hours ago; their codes go with them. Hourly replaces the schema's "Daily" (owner, 2026-12-20), so abandoned guest details live 24 to 25 hours, not up to 48.
- **Reload**: the intent id lives only in the page. A reload of `/book` starts a new intent.

### What the guest sees

- **Confirmed page**: shows only "Confirming your booking...", claims the link and redirects to `/manage/[token]?new=1`. It never shows booking data.
- **Manage page**: `?new=1` adds a success banner. Cancel, Pay balance and Invoice say "not available yet" until 1d. The change history and review sections are hidden until they have data.
- **Manage response** (owner, 2026-12-24): only the AC-36 fields. S04 page 7 also lists the assigned room and the charges, and the owner approved a checked-in and checked-out stage (2026-12-05). Each comes with the feature that creates its data. Reason: nothing in 1b can check a guest in or add a charge, so the fields would always be empty.
- **Closed branch or inactive room type** (owner, 2026-12-24): the link still works and shows the names. Reason: a closed branch keeps its reservations (schema section 7), and the guest must still see the booking. The usual lookups return 404 for these, so the manage view needs its own.
- **Emails**: the code email and the confirmation email go through the existing outbox, English only. The code email can take up to 30 seconds to leave.
- **Two manage tokens**: the emailed link and the claimed link are different tokens for the same reservation.

### Build split

Six parts, backend first, each leaving a working site. The manage page comes before `/book`, because `/book` ends by redirecting to it.

## Where every value comes from

| Value the feature needs | Source | Status |
| --- | --- | --- |
| Name, email, phone, country | Guest input, checked against the schema rules (150 characters, 254 lower-case, E.164, ISO 3166-1 alpha-2) | Decided |
| Adults, children | `adults` = guest count, `children` = 0 (Spec 01) | Decided |
| Subtotal, taxes, total, nightly rate, tax lines | Server price calculator at step 1, saved in `checkout_intents.quote` | Decided |
| Tax rule id, calculation method, rate, unit amount | An internal quote in `availability`; the public quote response does not change | Decided |
| Required payment | 0 for pay after checkout (schema) | Decided |
| Pay after checkout offered | Branch row in `system_settings`, else the global row | Decided |
| Outstanding balance | An `OPEN` `outstanding_balances` row for the lower-case email, through a `billing` service | Decided |
| Unpaid limit (2) | S08, stored in `app.booking.*` | Decided |
| Code length, life, wrong guesses, requests (6 digits, 10 minutes, 5, 3 per 15 minutes) | S08, stored in `app.booking.*` | Decided |
| Code hash | HMAC-SHA256 of the code plus the intent id (schema table 36) | Decided |
| Code hash key | A new secret environment variable | Open: the owner adds it to the env files |
| Rate limit numbers | Owner, 2026-12-20; `app.booking.*`, then S08 | Decided |
| Intent life (24 hours), cleanup ages (1 hour, 24 hours) | Schema table 35 | Decided |
| Cleanup interval (1 hour) | Owner, 2026-12-20; `app.booking.intent-cleanup-interval` | Decided |
| Reservation number | Branch code, injected `Clock` in the branch timezone, `SecureRandom` | Decided |
| Manage token | 32 random bytes, stored as SHA-256 | Decided |
| Manage token expiry | End of the check-out date plus 30 days, branch timezone (S08) | Decided |
| Legal version ids, versions, effective dates | `legal_document_versions` | Decided |
| Legal text | Backend JSON files. Draft `0.1` is the text the frontend showed first; `1.0` holds the owner's answers (made-up company details) | Decided for dev and staging. Open for production: a lawyer's review and the Before production gates |
| `content_hash` | SHA-256 of the file | Decided |
| Marketing consent row | `marketing_opt_in`; source `BOOKING`; the accepted privacy version; IP and browser of the verify request | Decided |
| Source, status, payment option | `ONLINE`, `PENDING`, `PAY_AFTER_CHECKOUT` | Decided |
| Payment status on the manage page | Fixed until 1c: `UNPAID`, paid 0, balance = total | Decided |
| Guests on the manage page | `adults` + `children` | Decided |
| Price lines on the manage page (`nights`, `rateMinor`, `amountMinor`) | `reservation_nights`, grouped by rate | Decided |
| Tax lines on the manage page (`code`, `name`, `amountMinor`, `inclusive`) | `reservation_tax_lines` | Decided |
| Wrong link limit (10) | Owner, 2026-12-20; new `app.booking.wrong-manage-links-per-ip`, with the window from `app.booking.rate-limit-window` | Decided |
| Branch, room type and theme names | The owning services; on the manage page the current names, whatever the status | Decided |
| Client IP for rate limits | The same source as the sign-in rate limit | Decided |
| "Today" and every expiry time | Injected `Clock` | Decided |
| Guest language | `en` | Decided |

## Acceptance criteria

Part 1, legal documents:

- **AC-1**: `GET /api/v1/legal-documents` returns the id, version and effective date of the current version of each type. A version dated in the future is not returned before its time.
- **AC-2**: `GET /api/v1/legal-documents/{type}` returns the current version and its text sections. An unknown type, or no current version, returns 404.
- **AC-3**: The app does not start if a version row has no file or the file's hash differs from `content_hash`.
- **AC-4**: The seed loads versions `0.1` and `1.0` of the three documents in dev and staging, and `1.0` is the current one, is safe to re-run, and does not load in production or tests.
- **AC-5**: `/legal/[doc]` shows the API's text, version and date. Backend down shows the retry state. A known document with no current version shows its tabs and a "not published yet" notice; an unknown slug is a 404. No legal text or version remains in the frontend.

Part 2, create intent and code:

- **AC-6**: A valid request returns 201 with the intent id only. The intent is `OPEN` and holds the lower-case email, the frozen price equal to the quote for that stay, required payment 0 and `expires_at` 24 hours later. One code email is queued. No reservation exists and no inventory changes.
- **AC-7**: A price or total sent in the request has no effect.
- **AC-8**: A missing or invalid name, email, phone or country returns 400 `VALIDATION_FAILED` with field errors, and nothing is saved.
- **AC-9**: Refused stays return the Spec 01 codes in the same order. An unknown or inactive room type, or a closed branch, returns 404. A sold-out stay returns 409 `ROOM_UNAVAILABLE`.
- **AC-10**: A branch that does not offer pay after checkout, or a card option, returns 409 `PAYMENT_OPTION_NOT_OFFERED`.
- **AC-11**: An email with an open outstanding balance at any branch returns 409 `OUTSTANDING_BALANCE`.
- **AC-12**: An email with 2 active unpaid reservations returns 409 `UNPAID_LIMIT_REACHED`. With 1 it is accepted. Cancelled and no-show reservations do not count.
- **AC-13**: A version id that is missing, not current or of the wrong type returns 409 `LEGAL_VERSION_CHANGED`. No current version returns 503 `BOOKING_UNAVAILABLE`.
- **AC-14**: The checks run in this order and only the first problem is returned: input, stay rules, availability, payment option, outstanding balance, unpaid limit, legal versions.
- **AC-15**: The same `Idempotency-Key` and email return the first intent and send no second code. The same key with another email returns 409 `IDEMPOTENCY_KEY_REUSED`.
- **AC-16**: The fourth create for one email in 15 minutes, or the eleventh from one IP, returns 429 with `Retry-After`. The numbers come from settings.
- **AC-17**: The code is 6 digits. `guest_tokens` stores only a keyed hash. The raw code exists only in the code email: it sits in `email_outbox.params` until the email is sent, replaced or given up, as reset links do (owner, 2026-12-23). No code appears in a log.
- **AC-18**: A new code revokes the old one. The fourth code for an intent within 15 minutes returns 429, and one more is allowed after the window.
- **AC-19**: A new code or a verify on an intent older than 24 hours returns 410 `CHECKOUT_EXPIRED`. An unknown intent returns 404.
- **AC-20**: The hourly job deletes intents completed more than 1 hour ago or created more than 24 hours ago, with their codes. It leaves younger intents and all reservations.

Part 3, verify and hand-off:

- **AC-21**: A correct code returns 204. One transaction creates a `PENDING`, `ONLINE`, pay-after-checkout reservation with no room, the intent's guest data, legal ids and `terms_accepted_at`, one night row per night and the tax lines, and adds 1 to `booked_rooms` for each night. It marks the intent `COMPLETED`, consumes the code, queues the confirmation email and writes a `RESERVATION_CREATED` audit entry with a guest actor.
- **AC-22**: If the room price changed after step 1, the reservation still carries the frozen price.
- **AC-23**: A wrong code returns 400 `CODE_INVALID` and counts one guess. The correct code still works after 4 wrong guesses. The fifth wrong guess revokes the code. A revoked code, or one older than 10 minutes, returns 400 `CODE_EXPIRED`. Two guesses at once never pass the limit.
- **AC-24**: The eleventh verify in 15 minutes for one IP and email returns 429.
- **AC-25**: At verify, a check-in now in the past, a closed branch or inactive room type, pay after checkout turned off, an outstanding balance or a reached limit each refuse with their own code. Nothing is created, inventory is unchanged and the code stays valid.
- **AC-26**: A full night at verify returns 409 `ROOM_UNAVAILABLE`, and no night stays claimed.
- **AC-27**: When many guests verify at once for the last room, exactly one reservation is created and `booked_rooms` never passes `total_rooms`.
- **AC-28**: When an email with 1 active unpaid reservation verifies two intents at once, exactly one succeeds.
- **AC-29**: Opting in creates one `marketing_consents` row (granted, source `BOOKING`, the reservation and the privacy version). Not opting in creates none.
- **AC-30**: The reservation number has the agreed format, is unique, and a clash is retried.
- **AC-31**: Verify on a completed intent returns 204 and creates nothing.
- **AC-32**: The status endpoint returns only `OPEN` or `COMPLETED`. An unknown, expired or deleted intent returns 404. No response of create, new code, verify or status holds guest or booking data.
- **AC-33**: The first claim on a completed intent returns a manage token and sets `claimed_at`. A second claim returns 409 `LINK_ALREADY_CLAIMED`, and a claim on an open intent returns 409 `CHECKOUT_NOT_COMPLETED`. Two claims at once give one token.
- **AC-34**: The confirmation email goes to the guest with the reservation number and a working manage link. With SMTP down the booking still succeeds and the email waits in the outbox.
- **AC-35**: `guest_tokens` stores manage tokens only as hashes, and they expire at the end of the check-out date plus 30 days, branch time. The emailed link sits raw in `email_outbox.params` until the email is sent or given up, as booking codes do (owner, 2026-12-24). No token appears in a log.

Part 4, manage view:

- **AC-36**: A valid token returns the reservation number, status, payment status Unpaid, branch, room type, theme, dates, guests, the price breakdown, paid 0 and the balance. The prices come from the reservation's own rows, so a later price or tax change does not alter them. It returns no guest name, email or phone, and no internal id.
- **AC-37**: A missing, empty, malformed, unknown, expired, revoked or other-purpose token returns the same 404. The one exception is a header value with control characters, which gets 400 `BAD_REQUEST`. A token never returns another reservation.
- **AC-38**: The token works one second before its expiry and is refused after it.
- **AC-39**: The first 10 wrong links in 15 minutes from one IP return 404. After that, every request from that IP returns 429 with `Retry-After`, valid links included. A header value refused with 400 (AC-37) is not counted and stays 400. Valid links never use an attempt, and other IPs are not affected.
- **AC-40**: Every 1b endpoint works signed out and identically for each staff role. State-changing ones need the CSRF token. No endpoint returns data by reservation number or reservation id.
- **AC-48**: A valid link still returns the booking, with its names, after the branch or the room type becomes `INACTIVE`.

Parts 5 and 6, frontend:

- **AC-41**: The manage page shows the API data, loaded from the browser through `/api/*`. History and review are absent. Cancel, Pay balance and Invoice say "not available yet". A wrong link, a 429 and backend down each have their own state.
- **AC-42**: `?new=1` adds the success banner with the reservation number and the Pending text.
- **AC-43**: The confirmed page shows only "Confirming", claims the link and redirects. If the link is already claimed, or the intent is unknown, open or expired, it shows a message and no booking data.
- **AC-44**: `/book` reads the pay options and the legal versions from the API. Card options say "not available yet". Each refusal code shows its own message and the form stays filled: a balance disables the button, the limit disables pay after checkout, and a legal change reloads the versions and asks the guest to accept again.
- **AC-45**: In the code step, a correct code leads to the confirmed page, a wrong code can be retried, an expired code asks for a new one, "Send a new code" works and shows the limit message, and an expired checkout offers "Start again" with the stay kept.
- **AC-46**: `pnpm build` passes with no backend. `/book`, the confirmed page and the manage page import no sample data.
- **AC-47**: A browser test completes the whole flow against the local backend, reading the code from Mailpit.

## Assumptions

- Phone and country are required, as TC-006-02 says, although the columns allow null.
- `/book` has no "special requests" field (S04 lists none), so that column stays empty.
- The manage token travels to the API in a request header, never in an API URL, so it cannot land in an access log.
- Opening the manage link writes no audit entry, because it changes nothing.
- The claim window is 1 to 2 hours. After that the confirmed page says "check your email"; the emailed link still works.
- A reload of `/book` starts a new intent. The intent id is not stored in the browser.
- Signed-in staff who use `/book` are treated as guests (`ONLINE`, no employee).
- The 30-second outbox interval is kept. If the code feels slow in testing, lower `app.mail.poll-interval`.
- Net paid is always 0 until 1c adds payments. 1c must then change the unpaid count.
- The browser test runs by hand, like the 1a ones. CI does not run it.
- Integration tests insert their own legal version rows, because tests never load the demo seed.

## Open decisions

- **Final legal text** (owner): needed for production only. `docs/legal-text-draft.md` still has parts in brackets. It does not block 1b on dev.
- **Code hash key** (owner): add the new secret to the env files before Part 2 runs.
- **Raw manage link in the outbox** (owner, in 1d): accepted for 1b (AC-35). Look at it again when the link can cancel a booking.
- **Docs sync after the build**: S04 page 4 (checks at submit) and page 6 (the confirmed page shows no summary), S08 (rate limits, cleanup interval).
- **Known limits until 1d**: test bookings never free their rooms, so reset the dev database when a branch sells out. A guest who loses both the page and the email has no recovery until staff resend (Phase 2) or booking history (1e).

## How to build it

Backend first in each part. One branch per part, the same name in both repos for Part 1.

1. **Legal documents** (both repos):
   1. `admin`: text files, a reader, the startup hash check, the two endpoints
   2. Seed rows for version `0.1`; open the routes in `SecurityConfig`
   3. Tests for AC-1 to AC-4, then `./mvnw verify`
   4. Frontend: `/legal/[doc]` from the API; remove the legal text and versions from the messages and `features/legal/sample-data.ts`
2. **Create intent and code** (backend):
   1. `app.booking.*` settings and their properties class
   2. `availability`: the internal quote with full tax details
   3. `billing`: the outstanding balance check
   4. `auth`: issue and check an email code (the guarded statements of schema table 36)
   5. `notifications`: guest emails in the outbox, and the code template
   6. `reservations`: the intent service and controller, idempotency, rate limits, the cleanup job
   7. Tests for AC-6 to AC-20
3. **Verify and hand-off** (backend):
   1. `availability`: claim the nights in date order with the guarded update
   2. `reservations`: reservation creation with the per-email lock, the number generator, the re-checks
   3. `admin`: the marketing consent row. `auth`: manage tokens. `audit`: a guest entry
   4. The confirmation email template; the status and claim endpoints
   5. Tests for AC-21 to AC-35, the concurrency tests (AC-27, AC-28) first
4. **Manage view** (backend, from `main` after Part 3 is merged):
   1. `config`: the new setting, and a check on `RateLimitBuckets` that uses no attempt
   2. `auth`: `ManageTokenService` finds the reservation id of a live `MANAGE` token
   3. `branches` and `rooms`: name lookups that ignore status
   4. `reservations`: the response DTO, the night and tax line queries, the service, the limiter and the controller
   5. Open the `GET` route in `SecurityConfig`
   6. Tests for AC-36 to AC-40 and AC-48; AC-40 covers every 1b endpoint, signed out and for each staff role. Then `./mvnw verify`, the test case rows and the tracker
5. **Manage and confirmed pages** (frontend): AC-41 to AC-43
6. **`/book` and the code step** (frontend): AC-44 to AC-47, then the test case rows in `context/test-cases.md` and the tracker
