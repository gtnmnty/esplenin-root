# Progress Tracker

Update this file after every meaningful implementation change.

## Current Phase

- Phase 0 Foundation done except Part 5 staging (deferred, 2026-12-13). Phase 1 Guest booking: 1a Search and price is built (Parts 1 to 5 merged, 2026-12-18); 1b Booking without a card is built (Spec 02, Parts 1 to 6 merged, 2026-12-25); its Part 1, legal documents, is merged (2026-12-20), Part 2, create intent and code, is merged (2026-12-23), Part 3, verify and hand-off, is merged (2026-12-24), and Part 4, manage view, is merged (2026-12-24). Part 5, manage and confirmed pages, is merged (2026-12-24); Part 6, `/book` and the code step, is merged (2026-12-25). 1c Card payment is complete (Spec 03): all five parts are merged (2026-12-25), and both checks are done (2026-12-26). 1d Cancel and pay balance is built (Spec 04): all four parts are merged (2026-12-25), and paying a balance and cancelling work with Stripe's test cards; its review findings are fixed and its documents are synced (2026-12-26). 1e Booking history is built (Spec 05): all four parts are merged, both checks are done, the review findings are fixed and the documents are synced (2026-12-26). Planning is complete (docs v0.4, schema v4.1)

## Current Goal

- Next: Phase 2a Queue and rooms (Scope 21, 23, 26, 27, 34, 37), from `docs/specs/06-queue-and-rooms.md`, ratified 2026-12-26. Part 1, read bookings, is built, audited, reviewed and checked in the running app (backend, 2026-12-27); Part 2, notices, is next. Phase 2 Front desk (S14) has five parts, 2a to 2e (see Next Up). The five parts of Phase 1 (1a to 1e) are built. 1e Booking history (Scope 13), from `docs/specs/05-booking-history.md`, is complete (2026-12-26, see Completed). Phase 1d, Cancel and pay balance (Scope 14, 15, cancellation email of 11), from `docs/specs/04-cancel-and-pay-balance.md`, is complete (2026-12-26, see Completed). Phase 1c, Card payment (Scope 8, refund email of 11), from `docs/specs/03-card-payment.md`, is complete (2026-12-26, see Completed). Phase 1b, Booking without a card (`docs/specs/02-booking-without-card/index.md`), is complete: all six parts are merged (2026-12-25). 1a is built, see Completed. Phase 0 (Foundation) is done except staging (Part 5), deferred on 2026-12-13. Sign-in, roles and branch rules (Part 3) and first Super Admin and passwords (Part 4) are complete. Done before them: repositories, Docker Compose, V1 migration, CI and baseline (Part 1), backend base and V1 on Neon (Part 2)

## Completed

- Project Documentation v0.4 (2026-11-24): brought in line with schema v4.1. v0.3 (2026-11-15) closed all open items
- Database schema v4.1 (39 tables) written as `hotel_schema_v4.1.md` (2026-11-24). `V1__init.sql` now holds the whole schema and was applied cleanly to a throwaway Postgres 18 (2026-11-25). The Neon `public` schema was reset on both branches before the new V1 was applied (Part 2)
- Context files drafted from v0.3: project-overview, architecture, code-standards, ui-context, ai-workflow-rules
- Phase 0 Part 1, CI and baseline (2026-11-26), complete except branch protection (see below):
  - Merged: backend and frontend CI, Dependabot and `.env.example`; Postgres 18 volume fix; local Postgres on host port 5433
  - Backend CI (`verify` and `scan`) also runs on pushes to `main`, with cached scan data (PR #7). Owner confirmed the run on `main` passed. The first backend CI PR (#3) was merged while failing; PR #6 fixed it (dummy datasource settings for tests, correct NVD key option)
  - Frontend: owner confirmed the CI and Dependabot runs in Actions are green
  - The scan suppresses CVE-2022-31691 for `spring-boot-devtools` only: Spring's advisory names IDE YAML editors, not this library
  - Dependabot ignores Spring Boot minor and major updates (pinned to 4.1.x)
  - Branch protection is not enforced: GitHub reports the frontend ruleset needs a GitHub Team organization account on a private repo. Blocking a failing PR is untested. Until then, check that CI is green before every merge
  - Dependency updates squash merged: backend Spring Boot 4.1.3 and Maven 3.10.2 (owner confirmed both CI jobs passed on `main` at `c753d7f`); frontend Tailwind CSS and `@tailwindcss/turbopack` 4.3.5 (owner's local `pnpm build` passed afterwards)
  - Backend dependency updates merged (2026-12-25, PRs #50 to #54): Stripe 35.0.0, ShedLock 7.13.0, Spring Boot 4.1.4, Sentry 8.69.1, Cloudinary 2.8.0. CI passed on `main` at `bb0ca13`, which has the first three; the runs for Sentry and Cloudinary had not finished when this was written
  - `react` and `react-dom` versions match (both 19.3.0). TypeScript compatibility has been checked (owner, 2026-11-27); the project stays on `^5`. `@types/node` 26 is ignored (Node is pinned to 24)

- Follow-ups (2026-11-27), committed:
  - UI checks: status chip and `--text-muted` contrast computed, and French font subsets checked; results are in `ui-context.md`
  - Forgot-password limits added to S08 in the project document
  - `NEXT_PUBLIC_GRAPHQL_URL` removed from the frontend env files
  - Added to `pom.xml` (backend PR #9): jjwt, MapStruct, springdoc, Stripe, Cloudinary, Bucket4j, Resilience4j, Caffeine, ShedLock, Sentry, and the Spring Boot AspectJ starter (for Resilience4j annotations). `./mvnw verify` passed with Docker running
- Phase 2a Queue and rooms (Spec 06), in progress:
  - Part 1, read bookings (AC-1 to AC-7, AC-41): built on backend `feature/23-desk-reservations` (2026-12-27). `POST /staff/reservations/search`, `GET /staff/reservations/summary` and `GET /staff/reservations/{id}` for all four staff roles, each inside one branch. A booking with a room shows the room number and the building. `page` and `size` are query parameters; everything else of a search is in the body. The inventory job no longer counts rooms in a building that is not `ACTIVE`. All 841 backend tests passed. `/check verify` drove the running app with bookings made through the public API: 77 checks passed, on a throwaway database with made-up keys, and the log held no guest data or token. Payments, refunds and room assignments were written straight to the database, because no screen does that yet. Audit: `reports/14-phase-2a-part-1-audit.md`, four Low findings, all fixed. Review: `docs/reviews/2026-12-27-phase-2a-part-1-read-bookings.md`, fixed except one point for the owner (Open Questions)
- Phase 1c Card payment (Spec 03). All five parts merged (2026-12-25), `/check review` done (2026-12-25, see Open Questions for its two open points) and `/check verify` passed (2026-12-26):
  - Part 1, card options and start payment (AC-1 to AC-14): merged (backend PR #56, 2026-12-25). `POST /checkout-intents/{id}/payment` creates one PaymentIntent per checkout; a card checkout is 404 on the email code endpoints; the unpaid limit is for pay after checkout only. `./mvnw verify` passed (517 tests)
  - Part 2, webhook and the paid reservation (AC-15 to AC-26): merged (backend PR #57, 2026-12-25). `POST /webhooks/stripe` checks the signature on the raw body (256 KB limit) and books in one transaction; the manage view shows the real status, paid amount and balance; the unpaid count uses net paid. `./mvnw verify` passed (580 tests)
  - Part 3, room gone, refunds and orphan payments (AC-27 to AC-36): merged (backend PR #58, 2026-12-25). A paid stay that is no longer possible is saved `CANCELLED` with its payment and a waiting refund, and the guest gets an email; `RefundJob` sends refunds every 30 seconds; money without a booking is refunded inside the webhook request. The whole backend suite passed (610 tests)
  - Part 4, confirmed and manage pages (AC-37 to AC-42): merged (frontend PR #38, 2026-12-25)
  - Part 5, content policy, `/book` card options and `/book/payment` (AC-43 to AC-53): merged (frontend PR #39, 2026-12-25). `pnpm build` and `pnpm lint` passed, and the browser tests with a stand-in for Stripe.js
  - Checked in the running app with signed test events and a made-up Stripe key: a down payment ends on the manage page, a room-gone payment shows its page and sends its email, and an orphan refund that Stripe refuses answers 500 and keeps nothing
  - Checked with the owner's Stripe test account (2026-12-25): `e2e/card-booking-flow.spec.ts` 3 of 3 (AC-47 to AC-49). Two guests paid for the last room at the same moment: one was booked, the other was cancelled, got its email and its refund, which Stripe confirmed as succeeded. A payment with no checkout intent was refunded. The card form shows cards only. No secret in the backend log
  - Found in that run: `stripe listen` needs `--latest`. Without it events come in the account's default API version (`2026-05-27.dahlia`), the app answers 500 and books nothing
  - `/check verify` (2026-12-26): PASS, all 53 criteria have evidence, no bug found. Run on the real app with Stripe test mode: payments, declined and 3-D Secure cards, repeated and simultaneous events, a rollback in the middle of a booking, ten real payments at once for the last room (1 booked, 9 refunded), two app instances sharing the refund job, no Redis, and orphan payments. No secret in the logs and no card data in any table. `./mvnw verify` 745 of 745, `pnpm build` and `pnpm lint` clean, browser tests 90 of 90 (`payment-pages` 10, `booking-pages` 51, `manage-pages` 26, `card-booking-flow` AC-47 to AC-49)
  - Now also checked with real Stripe: a refund that fails, and Stripe being unreachable or refusing the API key during a refund. Stripe first reported the failing refund as succeeded and about two minutes later as failed; the row followed
  - Proven by automated tests only: fifty payments at once, the 409 for a completed checkout, the refusal for an open outstanding balance, a refund event before its Stripe id is saved, Stripe rate limits and server errors, and the slow and failed states of the confirmation page. The page policy header was read on the dev server, not on a production server
- Phase 1e Booking history (Spec 05). All four parts merged, both checks done and their findings fixed, documents synced (2026-12-26):
  - Part 1, link request and email (AC-1 to AC-9): merged (backend PR #63). `POST /history/link` answers 202 for every address. An allowed request answers no sooner than 500 ms (`app.booking.history-link-min-response`, a value chosen in the build), so the time shows no booking either
  - Part 2, list, session and manage access (AC-10 to AC-21): merged (backend PR #64). `GET /history/bookings`, `POST /history/session`, and the three manage endpoints with a session. The wrong-link limit now lives in `ManageBookingRateLimiter.open` only. `./mvnw verify` passed (807 tests)
  - Part 3, `/history` and `/history/bookings` (AC-22 to AC-28): merged (frontend PR #45). `/history/[token]` and its sample data are deleted. `/manage` and the list share `features/booking/use-link-fragment.ts`
  - Part 4, `/manage` with a session (AC-29 to AC-32): merged (frontend PR #46). A dead link or session is not asked again until the next page load, also on `/manage/payment`
  - Audits: no Critical or High in any part. Every finding is fixed, Low ones too (owner, 2026-12-26)
  - Browser tests with mocked calls: 158 of 158 (`history-pages` 31, `manage-session-pages` 35, `manage-pages` and `manage-payment-pages` 59 unchanged, `auth-pages`, `staff-pages` and `manager-admin-pages` 33)
  - Run by hand against a real backend and Mailpit (2026-12-26): book, request the link, list, Open, reload, card form and back, cancel, and a new link that ends the old one and its session. No token in any request URL or body, or in the backend log
  - `/check verify` (2026-12-26): 32 of 32 criteria met on a throwaway database, with Redis unreachable and real Stripe test mode. A balance was paid from a session with a test card, then cancelled and refunded in full. No token was in the logs. Browser: Chrome only
  - `/check review` (`docs/reviews/2026-12-26-phase-1e-booking-history.md`): approve with nits, 3 Minors and 4 nits. All three Minors were reproduced in the running app, and all seven findings are fixed (backend PR #65, frontend PR #47; `./mvnw verify` 813 tests):
    - A new link stops the waiting email of the earlier one, which could arrive last with a dead link. A send that fails while its email is being stopped no longer brings it back; this also covers password links and booking codes
    - One IP may start 30 history sessions in 15 minutes (`app.booking.history-sessions-per-ip`), then gets 429. Before, there was no limit (191 per second), and a very large `guest_tokens` makes the answer time show whether an address has bookings
    - In a tab that has opened `/manage` or `/history/bookings`, `/book` opens the payment page with a full page load, so Back cannot put a private link beside Stripe's script. `/book` now empties its form as soon as the confirmed page has opened
- Phase 1d Cancel and pay balance (Spec 04). All four parts merged (2026-12-25), both checks done and their findings fixed, documents synced (2026-12-26):
  - Part 1, cancel (AC-1 to AC-10): merged (backend PR #60). `POST /manage/booking/cancel` frees the nights from today on, refunds everything held and queues the `BOOKING_CANCELLED` email in one transaction. The manage response has `branchCode`, and the balance of a closed booking is 0. `./mvnw verify` passed (652 tests)
  - Part 2, balance payment (AC-10 to AC-23): merged (backend PR #61). `POST /manage/booking/payment` returns the one open card payment of a booking or starts a new one. Cancelling closes it at Stripe first; the webhook marks it paid once, or refunds it when the booking is closed. `./mvnw verify` passed (727 tests)
  - Part 3, Cancel dialog (AC-24 to AC-26): merged (frontend PR #41). "Could not be cancelled" shows only when the API itself answered. After a timeout or a lost connection the text says that the cancellation may still be going through
  - Part 4, `/manage/payment` (AC-27 to AC-32): merged (frontend PR #42). It shares the card form with `/book/payment` and reads the booking again before every charge. Asked for by the owner in this part: the confirmed page of 1c opens `/manage` with a full page load, so Stripe's script is gone before the token is in the address. Because of that, `/book` empties itself on Back after a booking; the tab's session storage holds only a count of finished bookings
  - Audits: no Critical or High in any part. All Medium findings are fixed. The tests found one more bug, the `/book` form that kept the last guest's details after Back, fixed in Part 4
  - Browser tests with mocked or stand-in calls: 116 of 116 (`manage-payment-pages` 31, `manage-pages` 26, `payment-pages` 9, `booking-pages` 50)
  - Checked with the owner's Stripe test account (2026-12-25): a balance paid, a declined card and then a good one, a 3-D Secure card, and cancellations through to Refunded. Every webhook call was answered with 200, every payment of a cancelled booking had a succeeded refund, and no token or secret was in the backend log
  - `/check verify` (2026-12-25): 31 of 32 criteria met. AC-28 failed: the page could say "You were not charged" after a charge in another tab. Fixed, see the next line
  - `/check review` (`docs/reviews/2026-12-25-phase-1d-cancel-and-pay-balance.md`): approve with nits, 5 Minors, all fixed and merged (2026-12-26, backend PR #62, frontend PR #43). The 5 nits are left as they are
    - The cancellation email no longer says that nothing was charged while a card payment is still open. The manage response has a new field, `paymentOpen`, for the same reason
    - A balance paid at Stripe whose event never comes is recorded at the next payment start. A new job (`OpenPaymentJob`, every 5 minutes, `app.stripe.open-payment-interval`) closes or refunds the open payments of cancelled and no-show bookings
    - "Try again" after a card form that could not load no longer crashes the two payment pages. "Back to your details" keeps the details of a second booking
    - Tests: `./mvnw verify` 745 of 745, browser tests 120 of 120 (`manage-payment-pages` 33, `manage-pages` 26, `payment-pages` 10, `booking-pages` 51). All five cases were repeated with real Stripe test cards, with Stripe's events switched off where the case needs it
  - Not checked: which payment states Stripe refuses to cancel, a 3-D Secure check that leaves the page, a page the browser restores from its cache (simulated only), Firefox and Safari, a real screen reader
  - `/docs-sync` (2026-12-26): `CLAUDE.md`, `architecture.md`, `test-cases.md`, notes in Spec 02 and the frontend README updated; Spec 04 is `Implemented`. The project documentation is not updated yet (see Open Questions)

## In Progress

- Phase 0: `V1__init.sql` written from schema v4.1 and applied cleanly to a throwaway Postgres 18 by `./mvnw clean verify` (2026-11-25). Spring Boot Admin removed from `pom.xml` (it broke context startup). Backend layout decided: package by feature. Backend `chore/dev-environment` (remove Spring Boot Admin, pin Mailpit, pin Postgres 18 and Redis 8.2 test containers) was merged as PR #2. Root repo now has a GitHub remote. Env files in both repos have the shared values inlined (the `.env.common` files can be deleted)

- Phase 0 Part 2, backend base (2026-11-30), complete. Backend merged in PR #18 and the follow-up review fixes in PR #19. `./mvnw verify` passed (93 tests) on the review-fix changes:
  - `AppProperties` binds `app.cors-allowed-origins` and `app.client-ip`; other `app.*` keys are bound when their feature lands
  - `RequestIdFilter` runs before Spring Security. It always makes a new UUID and ignores any incoming `X-Request-Id` (backend branch `fix/request-id-trust`, 2026-11-30: no caller is trusted to choose the logged ID). It echoes the ID and puts it in the log MDC. Sharing one ID across NGINX and API logs is left for Part 5. Dev logs show it in the level pattern; staging and prod log ECS JSON
  - `GlobalExceptionHandler`: every error is RFC 7807 with a stable `code` (`ErrorCode`) and `requestId`. 401 and 403 from Spring Security are routed to it; a signed-out caller denied by method security gets 401, a bad CSRF token gets `CSRF_INVALID`. Validation errors list `fieldErrors` with `field`, `code` (constraint name, for translation) and `message`, for request bodies and for parameters. 500 bodies carry no detail. `ProblemErrorController` replaces Boot's `/error` body, so container-level errors (firewall, `sendError`) use the same shape
  - `SecurityConfig`: deny by default, stateless, no form or basic login, generated password removed. Headers CSP, HSTS, nosniff, `Referrer-Policy: no-referrer`, frame deny. CORS on `/api/**` from `APP_CORS_ALLOWED_ORIGINS` with credentials, exposing `X-Request-Id`. CSRF stays at the Spring default until Part 3. `server.forward-headers-strategy: native`, trusting loopback only; set `SERVER_TOMCAT_REMOTEIP_INTERNALPROXIES` to the NGINX address in Part 5
  - API docs are open without sign-in only where springdoc is enabled (dev), with a looser CSP on the docs paths. They list only `/api/v1/**` (`springdoc.paths-to-match`), so map every endpoint, including the Stripe webhook, under that path. Swagger UI checked by hand in dev: no CSP errors
  - TC-021-13, 14, 15 and 20 passing (`BackendBaseTests`, `ErrorDispatchTests`, `StructuredLoggingTests`, `ApiDocsDisabledTests`)
  - Review fixes (PR #19): startup refuses a CORS origin or client-IP secret that is still an unresolved `${...}`; a late firewall rejection returns 400; every 5xx handled by Spring MVC is logged; an invalid controller return value is `INTERNAL_ERROR`, not a client validation error
  - V1 applied to Neon, staging then production (owner, 2026-11-30): on both, 40 base tables (39 plus `flyway_schema_history`) and Flyway version 1. On production, `success` is true, the app started and no advisory lock remained
  - On the production run, Flyway used the pooled connection by mistake. The migration completed. The production deployment must set `SPRING_FLYWAY_URL` to the direct host (no `-pooler`)
  - To run the app locally against Neon, set `SPRING_DOCKER_COMPOSE_ENABLED=false`

- Phase 0 Part 3 split into 3a backend sign-in (built), 3b frontend base with a temporary landing page, 3c frontend sign-in (same branch name `feature/auth-sign-in`, merge the backend first)
- Phase 0 Part 3a, backend sign-in (2026-12-01), merged on 2026-12-01 (backend PRs #21 and #23, root PRs #13 and #15). `./mvnw verify` passed (138 tests, with the review and audit fixes):
  - `V2__employees_first_failed_login.sql` adds `employees.first_failed_login_at`; the schema file is updated
  - Endpoints under `/api/v1/auth`: `GET /csrf`, `POST /sign-in`, `POST /session/refresh`, `POST /session/sign-out`, `GET /me`
  - Cookies: `__Host-access` (JWT, Path=/, 15 min) and `__Secure-refresh` (Path=/api/v1/auth/session, until the family ends); both httpOnly, always Secure, no Domain, SameSite from `COOKIE_SAMESITE` (default Strict). `__Host-XSRF-TOKEN` (Path=/) is readable by JavaScript and sent back as `X-XSRF-TOKEN`
  - `app.cookie.secure` and `app.cookie.domain` were removed. `COOKIE_SECURE` and `COOKIE_DOMAIN` in env files are ignored. The env files in use set `COOKIE_SAMESITE=Strict`; `.env.common` is no longer used (owner, 2026-12-03)
  - Sign-in limits are in `app.auth.*` (S08 values). Rate limit: Bucket4j in memory per IP and email (Caffeine-bounded), behind `SignInRateLimiter`
  - Every request reloads the employee and checks that the session family is still active, so suspension, sign-out and refresh reuse end access at once
  - `CurrentStaff.requireBranch` and `branchScope` for service-layer branch rules; role hierarchy Super Admin > Manager > Supervisor > Receptionist
  - `AuditService.recordSystem` writes `ACCOUNT_LOCKED`. Login lines use logger `login`; refresh reuse logs `REFRESH_REUSE` on logger `security`
  - An unknown `Origin` is refused by the existing CORS check (403, plain body, not a problem detail)
  - Error codes added: `INVALID_CREDENTIALS` (401: unknown email, wrong password, Pending, locked), `ACCOUNT_NOT_ACTIVE` (403: suspended or deactivated, after a correct password), `TOO_MANY_REQUESTS` (429 with `Retry-After`). No `ACCOUNT_LOCKED` code
  - Review fixes (2026-12-01, merged): a locked account always gets `INVALID_CREDENTIALS`; `ACCOUNT_LOCKED` error code removed; the session is created in the same transaction as the reset counters; Spring's `/logout` disabled; `GET /me` needs sign-in by method security; an access token without subject or session claim is refused
  - Audit fixes (`reports/01-staff-sign-in-part-3a-audit.md`, 2026-12-01): CSRF cookie renamed `__Host-XSRF-TOKEN` (L-1); JWT checks allow 30 seconds of clock skew between instances (L-4); signing in ends the session the browser already had, so a shared front-desk PC never keeps the previous person's session (L-2). L-3 (set-password must refuse more than 72 bytes) goes to Part 4; L-5 left as is
  - Docs sync (2026-12-01): project document v0.4 (S04 page 11 errors, S07, S08 lock and refresh defaults, endpoint groups), `architecture.md`, `code-standards.md` and `test-cases.md` updated to match. Backup of the document before the edit in the session scratchpad only

- Phase 0 Part 3b, frontend base (2026-12-02), merged (frontend PR #10; audit fixes in PR #12). `pnpm lint`, `pnpm build` and `pnpm audit` pass; the owner tested the home page. Guide: `guides/01-phase-0-part-3b-guide.md`; audits: `reports/04`, `05` and `06`:
  - Tailwind with tokens: `app/tokens.css` is the only file with hex colors; `app/globals.css` links them to the shadcn names. Fonts through `next/font/google` (Plus Jakarta Sans, Cormorant Garamond, JetBrains Mono without preload)
  - next-intl without a URL prefix, English only (`i18n/request.ts`, `messages/en.json`, `global.d.ts` for typed keys); TanStack Query provider (`app/providers.tsx`); shadcn button, input, label and card
  - Temporary landing page at `/`. Page security headers in `next.config.ts` (nosniff, no-referrer, `frame-ancestors 'none'`); `X-Powered-By` off
  - Owner decisions (2026-12-02): edits to `components/ui/*` are allowed for corner sizes (`rounded-sm` for buttons and inputs, `rounded-md` for cards), the `link` and `destructive` colors and formatting; repeat Step 4 of the 3b guide after any `shadcn add --overwrite`. Frontend code uses 4 spaces per indent. Exact versions for all main dependencies. The `cross-spawn` audit failure on `main` is fixed by this branch's lockfile (7.1.2)
- Phase 0 Part 3c, frontend sign-in (2026-12-02), committed and merged (frontend PR #14, branch `feature/auth-sign-in`). Guide: `guides/02-phase-0-part-3c-guide.md`:
  - Dev-only `/api/*` forwarding in `next.config.ts`; API client with CSRF and one refresh at a time (`lib/api.ts`); sign-in form, session functions and role page in `features/auth/`; pages `/staff/login`, `/staff/front-desk`, `/staff/supervisor`, `/staff/manager`, `/admin`; route guard `proxy.ts`
  - Departure from the guide: `experimental.agentFeedback` stays off (turned off in frontend PR #12)
  - `pnpm lint`, `pnpm build` and `pnpm audit --audit-level=high` pass. Guide checks 1 to 22 pass in headless Chrome against a throwaway Postgres. Checks 23 to 25 (screen reader, Firefox, Safari) not run
  - React fix applied and merged (frontend PR #13): `react-dom` is 19.3.1 and matches `react`. The old mismatch made `pnpm dev` log "Incompatible React versions"
  - Audit `reports/07-frontend-sign-in-part-3c-audit.md` fixes (M-1 sign-in and sign-out share the refresh lock, L-1 to L-4, L-5 Playwright tests in `e2e/` run with `pnpm test:e2e`) are merged (frontend PR #15, branch `fix/auth-sign-in-audit`). The e2e tests run by hand, not in CI: they need the backend and a seeded database. M-2 is an open question below

- Auth pages from `design/auth/` (2026-12-03), frontend only, merged (frontend PR #17, branch `feature/auth-pages`): `/staff/login` (restyled), `/staff/forgot-password`, `/staff/set-password`, `/history`, `/staff/access-denied` and the 404 page. `pnpm lint`, `pnpm build` and `e2e/auth-pages.spec.ts` (4 tests, no backend needed) pass:
  - The mockups set the look. S04 and the owner decisions set the behavior, so "Keep me signed in", "Not used before", the invited email field and the booking reference field were left out. The sign-in page links to `/staff/forgot-password` (owner, 2026-12-03). One set-password page serves invitations and resets, with no strength meter, to match the Part 4 decisions. The invitation mockup's "you agree to the Terms" line was left out with that page
  - Forgot password, set password and `/history` only check the input, then say the feature is not available yet. They call no endpoint and read no token (forgot and set password were wired in Part 4c)
  - Checked in headless Chrome at widths 60 to 1280: no sideways scroll, and no vertical scroll at 1280x720. Below about 100px some long words split. Not checked: the real backend, Firefox, Safari, phones, screen readers
  - Nothing redirects to `/staff/access-denied` yet

- Phase 0 Part 4a, backend email outbox (2026-12-03), merged (backend PR #24, branch `feature/email-outbox`); CI passed on `main`. Guide: `guides/03-phase-0-part-4a-guide.md`; audit: `reports/08-email-outbox-part-4a-audit.md`. `./mvnw clean verify` passed (160 tests):
  - Features queue an email through `EmailOutboxService` in their own transaction. A ShedLock job sends due emails every 30 seconds. Each try is counted before sending, and no transaction is open while sending. Settings are in `app.mail.*`; `app.scheduling.enabled` is off in tests
  - Audit findings M-1 to M-3, L-1 to L-3 and L-5 to L-9 are fixed. L-4 was fixed in Part 4b; L-10 is an open question below
  - `params` are emptied when an email is `SENT` or `FAILED`. `last_error` holds class names and the server's 3-digit code only. Staging and prod refuse to send without encryption (`starttls.required`)
  - Not checked: the guide's manual Mailpit steps, Brevo, Neon

- Phase 0 Part 4b, backend passwords and first Super Admin (2026-12-05), merged (backend PR #25, branch `feature/auth-passwords`); CI passed on `main`. Guide: `guides/04-phase-0-part-4b-guide.md`. `./mvnw verify` passed (186 tests) on the branch:
  - `POST /api/v1/auth/forgot-password` and `POST /api/v1/auth/set-password`; error code `TOKEN_INVALID`; link lifetimes and forgot-password limits in `app.auth.*` (S08 values); links are built from `app.frontend-url`
  - The password rule (`validation/StaffPassword`: 8 to 64 characters, at most 72 bytes) covers set password and sign-in, which closes Part 3a audit L-3
  - The first Super Admin command (`SuperAdminSeed`) runs only when `app.seed.super-admin-email` is set. `SEED_SUPER_ADMIN_EMAIL` in `.env.example` is not read yet
  - Review findings L-1 to L-3 are fixed. The seed command was checked by hand (owner, 2026-12-05)

- Remaining pages from `design/` (2026-12-05), frontend only, merged (frontend PRs #18 and #19, branch `feature/design-pages`). Built by three frontend agents and checked by a QA agent in five rounds; every route passed the final QA round. `pnpm lint`, `tsc` and `pnpm build` pass; the five Playwright specs in `e2e/` (guest, booking, staff, manager-admin, auth) pass 43 of 43 with no backend:
  - Guest: `/`, `/rooms`, `/rooms/[roomTypeId]`, `/legal/[doc]`, `/privacy`, `/history/[token]`, `/book`, `/book/payment`, `/booking/[checkoutId]/confirmed`, `/manage/[token]`. Staff: `/staff/front-desk`, `/staff/supervisor`, `/staff/manager`, `/admin` (the Manager and Super Admin pages reuse the Front Desk and Supervisor sections)
  - No endpoint is called except the auth session. Pages use sample data (`features/<area>/sample-data.ts`, marked `shortcut:`); every valid form submit shows "not available yet". Prices on guest pages come from `features/rooms/pricing.ts` for display only, until the price API exists. The payment page has a placeholder for Stripe's card form and no card inputs
  - Shared pieces: `components/shared/` (status chip, price breakdown, money, modal, side panel, states, form fields, KPI card, SVG charts, data table, row menu), `features/guest-site/` (top bar, footer, search bar, room card), `features/staff/` (staff shell with the role check)
  - Messages are split per area in `messages/en/{guest,booking,staff}.json`, merged in `i18n/request.ts`. `features/auth/role-page.tsx` and the `Landing` messages were removed (unused)
  - Charts are SVG and every non-auth page uses the `--auth-*` palette; both are now recorded in `ui-context.md` (owner, 2026-12-05)
  - Owner decisions applied (2026-12-05): Record payment refuses more than the balance owed; the Super Admin "Total revenue" card shows one total per currency (no conversion), and consolidated revenue or payments reports need one branch; a new legal version must be higher than the live one and cannot take effect in the past
  - Checked in Chrome (and Edge for the guest routes) at 320 to 1440: no sideways scroll, no axe violations at 1280 and 375. Not checked: Firefox, Safari, real devices, screen readers, other languages, a close visual comparison with the mockups
  - The homepage was then rebuilt from the Gilt mockup, merged (frontend PR #20)

- Domain model (2026-11-28): JPA entities and stored enums for every table except `shedlock`, checked against V1 by `ddl-auto: validate`, an enum-vs-CHECK test and save-and-reload tests (65 tests). Merged in PR #12 (base classes; auth, branches, admin, audit, notifications) and PR #15 (move to `models/entity` and `models/enums`; rooms, availability, `AssignedIdEntity`; reservations, payments, billing). Branch check-in and check-out times are now passed in on creation; the branches service must read the S08 defaults from configuration

- Phase 0 Part 4c, frontend password pages (2026-12-06 to 2026-12-07), merged (frontend PRs #21 and #22, branch `feature/auth-passwords`). Guide: `guides/05-phase-0-part-4c-guide.md`. `pnpm lint` and `pnpm build` pass; `pnpm test:e2e` passes 57 of 57 against the local backend:
  - Forgot password and set password call the Part 4b endpoints. The token is read from the URL fragment only at submit. Sign-in uses the same password rule as the backend (8 to 64 characters, at most 72 bytes; spaces count)
  - A security audit found no Critical or High issue; its findings and the follow-ups are fixed. After a new password the page ends any open session, then loads `/staff/login`
  - The session tests were stale since the staff pages (PR #18): "Log out" is now in the account menu
  - The guide's 16 manual checks against the local backend passed (owner, 2026-12-07): reset email, link, expiry, limits, seed invitation (TC-057-02), no token in the backend log. Not checked: staging, Brevo

- Phase 1a Part 2, inventory service and daily job (2026-12-14), merged (backend PR #31, branch `feature/3-inventory-job`). Spec: `docs/specs/01-search-and-price.md` (AC-13, AC-14, AC-19 to AC-23):
  - A job at app start and every 24 hours keeps one `room_type_inventory` row per active room type and night of the booking window, and recounts `total_rooms`. It never changes `booked_rooms`
  - Repositories moved to `<feature>/repositories/` (owner, 2026-12-14). They are `public` for that reason, and `RepositoryAccessTests` fails the build if another feature imports one
  - `./mvnw verify` passed (228 tests); TC-003-06 to 12 passing. Checked by hand against the local database before the review fixes: 243 rows, and a retired room lowered and then restored the count
  - `/review`: no Critical or High finding. Leftovers and the separate count service are fixed; closed buildings is an open question below
  - Not checked: two app instances at once (TC-034-06), the 24 hour repeat, a lock left by a killed app, Neon

- Phase 1a Part 3, search and quote (2026-12-14), merged (backend PR #32, branch `feature/3-search-and-quote`). Spec: `docs/specs/01-search-and-price.md` (AC-3 to AC-12 on the API side, AC-15, AC-24 to AC-29):
  - `GET /api/v1/availability` returns each matching room type with its availability and stay total. `GET /api/v1/room-types/{id}/quote` returns the full price breakdown. Both are public and use one price calculator
  - New setting `app.availability.few-rooms-left` (3)
  - `./mvnw verify` passed (273 tests)
  - Not checked: the running app with the demo data, Neon, and the 500 ms search target (Phase 6)

- Phase 1a Part 4, search bar and `/rooms` (2026-12-15), merged (backend PR #35, frontend PRs #27 and #28). Spec: `docs/specs/01-search-and-price.md` (AC-30 to AC-39):
  - The homepage search bar and `/rooms` read the branch, theme and availability endpoints. The guest dropdown stops at the largest room of the branch (see Architecture Decisions). Stays the API refuses show one message per code
  - Test cases TC-001-01 to -06, TC-002, TC-003 and TC-017-01, -02 recorded in `context/test-cases.md`

- Phase 1a Part 5, room page and homepage (2026-12-18), frontend only, merged (frontend PR #29, branch `feature/3-room-page`). Spec: `docs/specs/01-search-and-price.md` (AC-40 to AC-46). Closes Phase 1a:
  - `/rooms/[roomTypeId]` reads the room type and its branch from the API. The "Your stay" box shows the API quote, with sold-out and refused-stay messages. The homepage carousels (`#rooms`, `#choose`) read room types too. When the backend is down the homepage drops the carousels, and the room page shows a retry state. Unknown ids still answer a real 404. The reviews section and the "reviews" header link are gone until Phase 5
  - `pnpm lint` and `pnpm build` pass, and the build is clean with the backend stopped. The guest page tests pass against the local backend (26 of 26, and 130 of 130 repeated five times). TC-001-07 to -09, TC-003-26, -27, TC-005-09 and TC-017-03 are passing
  - Review (`/review`): the price box shows the retry state, not a made-up message, for a refusal that is not a stay problem, and the gallery falls back to the room name as alt text (frontend branch `fix/3-room-page-review`)
  - Audit `reports/09-guest-rooms-audit.md` (2026-12-18): no Critical or High finding. `/book` and `/book/payment` now take the total and down payment from the API quote (M-1), so the room page and the booking pages cannot show different prices. Fixed too: room ids are encoded in API paths, one default guest count, the unused sample reviews and ratings removed. L-2 is left on purpose (see Open Questions)
  - Not checked: AC-41 and TC-005-10 (same-name tax lines in the price box; Vitest is not installed), the manual cases TC-003-23, -28 and TC-017-04, and TC-002-01 (no test can close a branch)
  - Still on sample data: pay options and the sold-out check on `/book` (the branch and room counts), and the confirmed, manage and history pages. 1b to 1e replace them

- Phase 1b Part 1, legal documents (2026-12-20), merged (backend PRs #41 and #42, frontend PRs #31 and #32, root PRs #43 and #45). Spec: `docs/specs/02-booking-without-card/index.md` (AC-1 to AC-5):
  - `GET /api/v1/legal-documents` and `/{type}` (public) serve the current version of each type from `legal/<type>/<version>.<locale>.json`. The app does not start if a row has no file or a file differs from `content_hash`. `db/demo/R__demo_legal.sql` loads version `0.1` of the three documents in dev and staging
  - `/legal/[doc]` reads the API: an unknown document is a 404, and a backend that is down or fails shows the retry state. The legal text and versions are gone from the frontend messages
  - Built through the loop-engineering workflow (`.claude/agents/`): auditor and principal review found no Critical, High or Medium issue. `./mvnw verify` 328 of 328, and CI passed on #42. Against a throwaway backend the full Playwright suite passed (82 tests) except the backend-down spec, which now skips when the backend is up (#32). TC-007-03 to TC-007-13 are passing (TC-007-13 by hand)
  - Checked by hand on a throwaway database: timeout (retry state after 5 seconds), recovery with "Try again", a 500 for a bad row (only that document shows the retry state), and the app refusing to start with a bad row
  - Step 6 (2026-12-20), legal text `1.0`: A.1 filled the owner's answers into the draft (root PR #48). A.2 shows a "not published yet" notice instead of a 404 when a document has no current version (frontend PR #34). A.3 added the Before production gates (root PR #49). B built `1.0.en.json` for the three documents and seeded them for dev and staging (backend PR #44, frontend PR #35, both merged). `./mvnw verify` 335 of 335 before the last test rename; against a seeded backend the legal specs pass 8 and the privacy retention table renders in the browser

- Phase 1b Part 2, create intent and code (2026-12-23), merged (backend PR #45, branch `feature/6-checkout-intent-code`); CI passed. Spec: `docs/specs/02-booking-without-card/index.md` (AC-6 to AC-20). Backend only:
  - `reservations/`: create a checkout intent (frozen server price, 24-hour life, `Idempotency-Key`), new code, the per-email and per-IP create limits, and the hourly `CheckoutIntentCleanupJob`. Checks run in the AC-14 order. `auth/EmailCodeService` issues the 6-digit code (keyed hash in `guest_tokens`, key `BOOKING_CODE_SECRET`) and queues the `booking-code` email. `billing/OutstandingBalanceService` serves the balance check. Settings live under `app.booking`. `RateLimitBuckets` moved from `auth/` to `config/`
  - Audit `reports/10-phase-1b-part-2-audit.md`: no Critical, High or Medium. L-1 closed by the owner rewording AC-17 (the raw code may sit in `email_outbox.params` until the email leaves; see Before production). L-2 to L-4 fixed: `verify` returns a `VerifiedCode` that `consume` needs, so Part 3 cannot consume without verifying and `consume` never opens a second connection. `./mvnw.cmd clean verify` 413 of 413
  - Passing: TC-006-01, -02, -04 to -10, TC-007-18, TC-009-01, -03, -04, -07 to -12. TC-006-03 (Should; also covers the history-link limit of 1e) is not written. TC-009-02, -05 and -06 wait for verify in Part 3

- Phase 1b Part 3, verify and hand-off (2026-12-24), merged (backend PR #46, branch `feature/6-checkout-verify`). Spec: `docs/specs/02-booking-without-card/index.md` (AC-21 to AC-35). Backend only:
  - `POST /checkout-intents/{id}/verify` (204, no body), `GET /checkout-intents/{id}` (`OPEN` or `COMPLETED` only) and `POST /checkout-intents/{id}/manage-link` (the one-time token). The code is checked outside the booking transaction; inside it a Postgres advisory lock on the email (`pg_advisory_xact_lock(1, hashtext(email))`), the intent read again under the lock, the code used up, the rules checked again, then `ReservationService.createOnline`
  - `availability/AvailabilityService.claimNights`: one guarded update per night in date order. `checkStay` runs the Spec 01 stay checks without the price, so at verify the nights are claimed last, as the spec orders
  - `reservations/ReservationNumbers` (`SecureRandom`, branch date); a clash on `reservations_number_key` retries the whole transaction, up to 5 times. `auth/ManageTokenService` (SHA-256 only; expiry the end of the check-out date plus `app.booking.manage-link-grace`, branch time; the claimed token copies the emailed one's expiry). `admin/MarketingConsentService`, `audit/AuditService.recordGuest`, the `booking-confirmed` email template
  - New settings `app.booking.verifies-per-ip-email` (10) and `app.booking.manage-link-grace` (30d); no new env var. New error codes `LINK_ALREADY_CLAIMED`, `CHECKOUT_NOT_COMPLETED`
  - Choices where Spec 02 is silent (2026-12-24, build): the status of an open intent past its life is 404, while verify on it is 410 (AC-19, AC-32); a completed intent keeps answering `COMPLETED` until the cleanup deletes it; a verify that loses a race with its twin (double click) answers 204 like AC-31; the confirmation email holds the name, reservation number and link only; `ReservationNumbers` is public so a test can force a clash
  - `./mvnw.cmd verify` 443 of 443. `/test` added 4 edge tests, and the `/check review` fix (`docs/reviews/2026-12-24-feature-6-checkout-verify.md`, Minor 1: `book()` checks expiry again under the lock) added one. `CheckoutVerifyTests` (27); the race tests ran three times, stable. Passing: TC-006-11 to -19 (new), TC-007-02, TC-009-02, -05, TC-011-01, -04; TC-009-06, TC-012-04, TC-019-01 partly

- Phase 1b Part 4, manage view (2026-12-24), merged (backend PR #47, branch `feature/6-manage-view`). Spec: `docs/specs/02-booking-without-card/index.md` (AC-36 to AC-40, AC-48). Backend only:
  - `GET /api/v1/manage/booking`, public, token in the `X-Manage-Token` header. `reservations/ManageBookingService` checks the IP block, finds the reservation through `auth/ManageTokenService.reservationOf`, then builds the answer from the reservation's own rows. A wrong link is one fixed 404
  - Response fields, for Part 5: `reservationNumber`, `status`, `paymentStatus`, `branchName`, `roomTypeName`, `themeName`, `checkIn`, `checkOut`, `guests`, `currency`, `priceLines` (`nights`, `rateMinor`, `amountMinor`), `subtotalMinor`, `taxLines` (`code`, `name`, `amountMinor`, `inclusive`), `totalMinor`, `paidMinor`, `balanceMinor`
  - New setting `app.booking.wrong-manage-links-per-ip` (10); no new env var, error code or migration. `RateLimitBuckets.waitTime` reads a limit without using an attempt. `BranchService.name` and `RoomTypeService.names` ignore status
  - Choices where Spec 02 is silent (build): `paymentStatus` is the constant `UNPAID` until 1c adds the enum; price lines follow the first night with each rate; tax lines keep the quote's order; the reservation, nights and tax lines are read in separate transactions, so look at it again when staff can change dates
  - Audit: no Critical, High or Medium. Second audit `reports/11-phase-1b-part-4-audit.md`: 4 Low. L-2 closed by the owner (keep the 400, see Architecture Decisions). L-1 (test for `Cache-Control: no-store`) and L-4 (two unused imports) fixed in `ManageBookingTests`. L-3 (separate reads) waits for staff date changes and then needs `REPEATABLE READ`
  - `/check review` (`docs/reviews/2026-12-24-feature-6-manage-view.md`): 1 Minor, 3 nits. The Minor was real: Tomcat logged the whole header line it refuses, token included. Fixed by logger `org.apache.coyote.http11.Http11Processor` at `WARN`, with a real server test, merged (backend PR #48)
  - 458 of 458 tests, 14 in `ManageBookingTests`. Passing: TC-006-20 and TC-012-06 to -08 (new), TC-012-01, -02, -05; TC-012-03 and -04 partly

- Phase 1b Part 5, manage and confirmed pages (2026-12-24), merged (backend PR #49, frontend PR #36, branch `feature/6-manage-pages` in both repos). Spec: `docs/specs/02-booking-without-card/index.md` (AC-41 to AC-43, AC-49 to AC-51):
  - Backend: `ReservationService.MANAGE_PATH` is `/manage#token=`, nothing else. Links already emailed as `/manage/<token>` stop working; only local test bookings have them
  - Frontend: `/manage` (`features/booking/manage-view.tsx`) reads the fragment, sends the token in the header only and keeps a fragment without a token, such as `#main` of the skip link, from closing the booking. The confirmed page (`claim-view.tsx`) claims once and moves to `/manage`. `manage-api.ts` checks the answers with Zod. The sample data and price code of the old pages is deleted
  - Choices where Spec 02 is silent (build): Invoice stays usable on a Cancelled or No Show booking, because S04 page 7 lists it under Documents and only Pay balance and Cancel under Actions; the banner shows only while the booking is `PENDING`; a 429 without `Retry-After` says "try again later"
  - Audit: no Critical or High, 1 Medium (the skip link closed the booking) and 3 Low, all fixed. Second audit `reports/12-phase-1b-part-5-audit.md`: 5 Low, all fixed. A 404 without the API's code can be retried, and so can the 429; `ReviewForm` is deleted until the review phase
  - `/check verify` passed on all six criteria against a real backend. `/check review` (`docs/reviews/2026-12-24-feature-6-manage-pages.md`): approve with nits, 3 Minors, all fixed. For 1d: a booking already on screen stays there when a refresh of it fails
  - 458 of 458 backend tests; `manage-pages.spec.ts` 8 of 8 with mocked calls; the hand-off also ran against a real backend and Mailpit. Passing: TC-012-09 to -11 (new), TC-012-03; TC-012-04 partly

- Phase 1b Part 6, `/book` and the code step (2026-12-24), merged on 2026-12-25 (backend PR #55, frontend PR #37, branch `feature/6-book-code-step` in both repos; deploy the backend first, because the page refuses a create answer without the total). Spec: `docs/specs/02-booking-without-card/index.md` (AC-44 to AC-47, AC-52 to AC-57). Closes Phase 1b:
  - `/book` reads the room, branch, price, pay options and legal version ids from the API (`features/booking/load-booking.tsx`, shared with `/book/payment`). The form creates the checkout (`book-form.tsx`, `checkout-api.ts`), the dialog checks the code (`code-dialog.tsx`), and the guest ends on `/manage`
  - Choices where Spec 02 is silent (build): a finished checkout also gets a new key, so /book never reopens it; a 404 at verify is "Start again", because the API uses one code for a lost checkout and a closed branch; the dialog cannot be closed while a request runs; typed details do not move to another stay; "See other rooms" opens `/rooms` with the same stay
  - Audit: no Critical or High, 4 Medium and 4 Low from the auditor and the principal review, all fixed. Among them: retired country codes (Germany was listed as `DD` and `DE`), and guest details in the URL when the form is sent before the page is ready
  - Second audit (`reports/13-phase-1b-part-6-audit.md`): 1 Medium and 9 Low, all fixed. Owner decisions (2026-12-24): step 1 also returns the frozen total and its currency, and the code dialog shows it; the balance refusal uses the backend's neutral text. The browser's booking calls stop after 30 seconds (no document gives a number). `features/rooms/sample-data.ts` is deleted
  - Review (`docs/reviews/2026-12-24-feature-6-book-code-step.md`): no blocker or major, 6 minor and 9 nits. The minors and four nits are fixed, five nits are left as they are. Owner decisions (2026-12-24): the unpaid limit text is neutral too, and a 404 at verify says the booking can no longer be completed. The CSRF read in `lib/api.ts` now ends with the request's own time limit
  - Tests: `./mvnw verify` 458 of 458. `booking-pages.spec.ts` 49 of 49, `booking-flow.spec.ts` 1 of 1 (a real booking). Passing: TC-006-21 to -46 (new). The real reloads (legal version, pay option) and sold out were also checked by hand. Not checked: a screen reader

## Next Up

- Rest of Phase 0 Foundation (S14): Part 3 sign-in and access (3a is merged; 3b is merged; 3c and its audit fixes are merged), Part 4 first Super Admin and passwords is complete (4a, 4b and 4c merged and checked), Part 5 staging is deferred (see Architecture Decisions, 2026-12-13). Next is Phase 1 Guest booking, built locally in five parts, each with its own spec:
  - 1a Search and price (Scope 1 to 5, currency part of 17): `docs/specs/01-search-and-price.md`. Built and merged (Parts 1 to 5)
  - 1b Booking without a card (Scope 6, 7, 9, 10, 12, confirmation email of 11), with the legal documents: `docs/specs/02-booking-without-card/index.md`. Six parts: 1 legal documents, 2 create intent and code, 3 verify and hand-off, 4 manage view, 5 manage and confirmed pages, 6 `/book` and the code step. Built and merged (Parts 1 to 6, 2026-12-20 to 2026-12-25)
  - 1c Card payment (Scope 8, refund email of 11): `docs/specs/03-card-payment.md`, ratified 2026-12-25. Five parts: 1 card options and start payment, 2 webhook and the paid reservation, 3 room gone, refunds and orphan payments (1 to 3 backend), 4 confirmation and manage pages, 5 page policy, `/book` and `/book/payment` (4 and 5 frontend). All merged (2026-12-25), both checks done (2026-12-26)
  - 1d Cancel and pay balance (Scope 14, 15, cancellation email of 11): `docs/specs/04-cancel-and-pay-balance.md`, ratified 2026-12-25. Four parts: 1 cancel, 2 balance payment (1 and 2 backend), 3 manage page, 4 `/manage/payment` (3 and 4 frontend). All merged (2026-12-25), review findings fixed and documents synced (2026-12-26)
  - 1e Booking history (Scope 13): `docs/specs/05-booking-history.md`, ratified 2026-12-26. Four parts: 1 link request and email, 2 list, session and manage access (1 and 2 backend), 3 `/history` and `/history/bookings`, 4 `/manage` with a session (3 and 4 frontend). All merged, both checks done, their findings fixed and the documents synced (2026-12-26)
- Phase 2 Front desk, in five parts, each with its own spec (owner, 2026-12-26):
  - 2a Queue and rooms (Scope 21, 23, 26, 27, 34, 37, and the approval, no-show and expiry emails of 11): `docs/specs/06-queue-and-rooms.md`, ratified 2026-12-26. Six parts: 1 read bookings, 2 notices, 3 actions, 4 no-show and Pending expiry job (1 to 4 backend), 5 desk pages, 6 desk actions (5 and 6 frontend). Part 1 is built (2026-12-27)
  - 2b Stay (Scope 29, 30, 31, 35, 36): ID check, check-in, check-out, cleaning job, room board and calendar, arrivals and departures, same-type transfer. No spec yet
  - 2c Desk money (Scope 28, 32): charges, payments recorded by staff, refunds to record, settling outstanding balances, and returning a failed card refund by cash or bank transfer. No spec yet
  - 2d Staff bookings (Scope 22, resend part of 33): walk-in and phone bookings, resend confirmation email. No spec yet
  - 2e Changes (Scope 24, 25, 41): reschedule, modify, extend, early checkout, Supervisor override. No spec yet
- Not in any phase yet, and both needed before production: the data retention job and the hourly backups (see Before production). The owner picks the phase; S14 is locked

## Open Questions

- `e2e/manager-admin-pages.spec.ts` "list states preview with ?preview" fails most of the time, also on a clean `main` (8 of 8 on 2026-12-24): the table still shows with `preview=empty`. The page runs on sample data. Not caused by Phase 1b Part 6 and not looked into yet
- Room type list on every page view (audit of the guest rooms, 2026-12-18, L-2): the guest dropdown reads every room type, page after page, on each homepage and `/rooms` view. Fine for ten room types (owner: leave it until the catalog grows). Then add an endpoint or a `maxGuests` field on `GET /branches`, or decide how stale a cached limit may be
- Inactive themes (found building Phase 1a, 2026-12-13): no document says whether room types of a deactivated theme are still shown. For now the theme list hides the theme, but the room type search and details still return its rooms. Decide before theme management (Scope 58).
- Phase 2a (Spec 06, 2026-12-26):
  - Closing a building (review of Part 1, 2026-12-27): the inventory job corrects the room count once a day. Until it runs, rooms of a building that just closed stay on sale. On a night that has more bookings than open rooms, one cancellation also puts one room back on sale until the job runs. Nothing in the app closes a building, retires a room or blocks one yet, so this cannot happen today. The feature that does one of these must correct the inventory in the same transaction, and the owner must decide whether a cancellation should also lower the room count
  - Assumed in the spec, not asked: desk pages refresh every 60 seconds and on focus; lists have 20 rows, 100 at most
  - Schema section 7, "Room status and cleaning" rule 5 (assigning a room) does not name the building status yet. Spec 06 AC-14 and AC-16 do. Add it with the owner's go
- Room blocks far ahead (found planning Phase 1a Part 2, 2026-12-14): schema section 7 refuses a block if any of its nights has no inventory row. Read literally, a room cannot be blocked past the booking window (26 nights ahead with the defaults). Decide before room blocks are built (Scope 42).
- Legal text, needed before production (not before Phase 1b, since Spec 02): the brackets in `docs/legal-text-draft.md` are filled with the owner's answers (2026-12-20; the company and contact details are made up). Version `1.0` of the three documents, built from it, is loaded by the dev and staging seed (Step 6 B, 2026-12-20). Production refuses bookings (503 `BOOKING_UNAVAILABLE`) until real version rows are loaded, and the production `V3` migration is held by the gates in Before production. The company and contact details are made up and no lawyer has read the text
- Phase 1b (Spec 02, 2026-12-20):
  - `BOOKING_CODE_SECRET` (at least 32 characters, the key for the email code hash) is set in `.env`, `.env.staging` and `.env.production` (owner, 2026-12-25). The app refuses to start without it. Tests use their own value
  - Docs sync after the build: S04 page 4 (balance and limit checks at submit, not on email entry; card options off in 1b; the phone hint), page 6 (the confirmed page shows no summary) and page 7 (`/manage#token=`), S08 (booking rate limits, hourly intent cleanup), and `architecture.md` and `code-standards.md` where they name the `/manage` path
  - History link form (found planning Parts 5 and 6, 2026-12-24): the manage link moved to the fragment so no server logs the token. Settled by Spec 05 (2026-12-26): the link is `/history/bookings#token=<token>`
  - Branch code in the manage response (found planning Parts 5 and 6, 2026-12-24): settled by Spec 04 (2026-12-25), which adds `branchCode`. Done in 1d Parts 1 and 3: the Cancel dialog's link opens `/rooms` with the branch and guests
  - A test booking frees its room only when it is cancelled from its manage link (since 1d): reset the dev database when a branch sells out. A guest who loses both the page and the email has no recovery until staff resend (Phase 2) or booking history (1e)
- Phase 1e (Spec 05, 2026-12-26):
  - Docs sync of the project documentation: done with the owner's go (2026-12-26) in S04 page 8, S08 and the public endpoint list. The edits listed under Phase 1b, 1c, 1d and the design pages are still to do
  - Assumed in the spec, not asked: a new link also revokes the address's live sessions; the email uses the `guest_locale` of the newest reservation; the new public POSTs follow the CSRF handling of the checkout POSTs (checked in Parts 1 and 2)
  - Release the backend and frontend of 1e together: the emailed link opens a page that only the new frontend has
  - Forgot password still takes the email's attempt before the IP's, and its answer time can show whether an account exists. The history link does neither. Decide whether to change it the same way
  - The index on `guest_tokens.email` covers the live history link only, not the sessions that a new link also revokes. Fine at today's size; it needs a migration later
  - Every session start stores a row until the data retention job exists. The limit of 30 per IP in 15 minutes slows this down but does not end it (2,880 rows a day from one IP, more from many). Together with the missing index a very large table breaks the equal answer time: measured on 2026-12-26 with 6 million rows, a link request took about 800 ms with bookings and 503 ms without
  - The 30 session starts are a value chosen during the review fixes, not by S08 or the owner. Each Open on the list uses one. Change the setting if it is wrong
  - In a tab that has opened a private page, "Back to your details" on `/book/payment` opens an empty form; the browser's Back keeps the details. Keeping them would mean storing guest details in the browser
  - `e2e/manage-payment-pages.spec.ts` AC-29 and an A-4 test of the manage specs fail now and then on a slow dev server. AC-29 passes 20 of 20 on a production build
  - Anyone who knows an address can end its link and open sessions by asking for a new link, 3 times in 15 minutes. The spec chose the revoking but does not name this cost. The owner decides whether it is accepted
- Phase 1d (Spec 04, 2026-12-25):
  - Docs sync still to do in the project documentation, which needs the owner's go: S04 pages 6 and 7 (`/manage#token=`, the balance can be paid until check-out, `/manage/payment`), S08 (10 payment starts and 10 wrong manage links per IP in 15 minutes, refund job every 30 seconds, open payment job every 5 minutes), S10 (hourly intent cleanup, the two payment jobs) and Partially refunded in the payment status lists
  - Test gap: no test compares the staff roles on `POST /manage/booking/payment`, as TC-006-20 does for the other guest endpoints
  - Oversold nights (audit of Part 1, A-1, Low, for Phase 2): cancelling on a night that is already oversold can put a room that does not exist on sale until the next inventory job (up to 24 hours). Today only a manual database change can oversell a night. Decide with room blocks and staff edits
  - Cancellation email (for Phase 2): it says that nothing was charged when the booking's only money is disputed or was already returned. Nothing creates such rows yet
  - Scheduled jobs share one thread (audit of the review fixes, 2026-12-26, Low): when Stripe does not answer, the refund job or the open payment job can hold up all emails, booking codes too, for 2 to 3 minutes. Fix: set `spring.task.scheduling.pool.size` to the number of jobs. Not done, because it is a new setting outside the review
  - The open payment job reads every open card payment on each run, those of open bookings too (Low). Fine at today's size; read them in pages once there are thousands
  - A balance paid on a booking that stays open, whose event never comes, is recorded only when the guest starts a payment again or cancels. The job leaves open bookings alone
  - Balance changed by staff (for Phase 2): if a balance changes without a card payment row and comes back to the same amount within 24 hours, Stripe can return the closed payment once. The attempt fails without a charge, and the next start repairs it
  - A failed 3-D Secure check that leaves the page returns to a plain card form without a message (accepted, Low): cards normally stay on the page
  - `/book` after a booking: with browser storage blocked, Back can still show the last guest's details
  - `card-booking-flow.spec.ts` starts 9 of the 10 payments one IP gets in 15 minutes, and three of its bookings keep their rooms. Manila Grande is sold out on 2026-12-30 in the dev database, so a second full run on 2026-12-25 fails
- Phase 1c (Spec 03, 2026-12-25):
  - Owner: on 2026-12-25 the local `.env` has the test-mode `STRIPE_SECRET_KEY` and `STRIPE_PUBLISHABLE_KEY`, but its `STRIPE_WEBHOOK_SECRET` is out of date (use the one `stripe listen --latest` prints). The example file names all three. From Part 1 on the app refuses to start without them, and the publishable key must start with `pk_`
  - Settled with the test keys (2026-12-25): the card form shows neither Link nor wallets. The webhook endpoint's API version is now in Before production
  - Review (`docs/reviews/2026-12-25-phase-1c-card-payment.md`, 2026-12-25): no blocker or major, 6 minor and 9 nits. Four minors and four nits are fixed on `fix/1c-review-findings`. The other two minors wait for the owner, before live keys:
    - Two environments on one Stripe account refund each other's payments, because each sees the other's as an orphan. Make one account per environment a hard rule (S12 plans it), or add an environment name to the PaymentIntent metadata
    - Nothing tells a guest about an orphan refund, and nothing looks for paid intents the webhook never booked. Choose a text for the "cannot find this checkout" page, and a job or an alert
  - Who receives the `PAYMENT_ORPHAN_REFUNDED` and `REFUND_FAILED` feed notices: settled by Spec 06 (2026-12-26), decision 2. Built in 2a Part 2
  - Stripe points not confirmed yet are listed at the end of Spec 03. Check each one before real cards are taken
  - Docs sync still to do in the project documentation: S08 (polling, refund job, Stripe timeouts, start-payment limit). Spec 02 AC-32 and `ui-context.md` are done (2026-12-25)
- S14 in the project documentation still has the old phase lines (the file was locked on 2026-12-13). Phase 1 must add pay after checkout (Scope 9), booking history (13) and paying the balance online (15). Phase 5 must add reviews (18)
- Oracle: the owner has an account (2026-11-29). The server is set up in Part 5 (staging)
- Email outbox (audit `reports/08-email-outbox-part-4a-audit.md`, 2026-12-03):
  - L-10, for Part 5: check that Brevo click tracking is off, so the token is not stored in a tracking link
- Oracle Always Free may reclaim an idle server. Check CPU, network and memory after one week
- Frontend page security, left open on purpose (audit `reports/06-frontend-base-security-audit.md`, 2026-12-02):
  - L-1: HSTS and a script policy (CSP) on pages. Check HSTS on staging (Part 5) and add it if Vercel does not. The CSP is not part of Part 5 (owner, 2026-12-08): design it before the Phase 1 guest and payment pages go live. A nonce-based CSP needs dynamic rendering, and the Next 16 docs say partial prerendering (`cacheComponents: true`) cannot use nonces, so choose between nonces without the static shell and the experimental SRI hashes then. Decided for 1c on 2026-12-25 (see Phase 1c decisions): one policy without nonces, built in Spec 03 Part 5. Stripe must be allowed; there is one `proxy.ts`, shared with the 3c route guard
  - L-3: pin the GitHub Actions to full commit IDs in both repos (owner, 2026-12-08: backend too), in Part 5b before the self-hosted runner arrives. Dependabot keeps pinned IDs updated
- Design pages (`feature/design-pages`, 2026-12-05):
  - In a production build, unknown ids on `/rooms/[id]`, `/legal/[doc]`, `/book`, `/book/payment` and `/booking/[id]/confirmed` show the 404 page with `noindex`, but answer HTTP 200 (the partial prerender shell is sent first). Dev answers 404. Revisit when these pages read real data
  - Docs sync needed (S02, S04, S08) for the owner decisions of 2026-12-05 below: branch closure emails guests, staff Reactivate, payment cap, legal version rule, revenue per currency
  - Staff Reactivate: decided, but not built until S04 lists it
  - The expired history link text hard-codes "30 days". Settled by Spec 05 (2026-12-26): the page texts name no number of days (AC-25); done in 1e Part 3
- `/history`: the `design/auth/html/booking.html` mockup asks for a booking reference and an email. S04 page 8 asks for the email only, which was built
- Refresh reuse after a reload (audit `reports/07-frontend-sign-in-part-3c-audit.md`, M-2, 2026-12-02): if the page reloads after the backend rotates the refresh token but before the browser gets the answer, the next request sends the old token again. The backend ends the session and logs `REFRESH_REUSE`, and the person must sign in again. It showed up in an early Playwright test that reloaded two tabs at once, so a quick reload is enough, not only a slow connection. Accepted for now. Decide again if staff pages get forms where a sign-out loses work, or if staging logs show many `REFRESH_REUSE` warnings. Option if needed: the backend accepts the last used token for a few seconds. That reverses the "no grace window" decision of 2026-12-01 and weakens theft detection for that time

## Before production

Things that must be true before a real guest uses the site. The privacy text (`docs/legal-text-draft.md`, `privacy.retention`) promises both of the first two, so the `1.0` legal text must not go live in production while either is open (recorded 2026-12-20, Step 6 A.3).

- **Data retention job**: not built, in no phase. One ShedLock job (like `InventoryJob` and `EmailOutboxJob`) applying `hotel_schema_v4.1.md` section 6:
  - Delete expired `refresh_tokens`, `verification_tokens` and `guest_tokens`; `checkout_intents` (1 hour after completion, 24 hours after creation if never completed; the privacy text promises this clean-up runs hourly); `room_type_inventory` 30 days after the stay date; `notifications` and `email_outbox` after 90 days; `data_requests` after 3 years
  - Set `processed_webhook_events.payload` to null after 30 days
  - After the legal period (5 years), anonymize the guest name, email and phone on reservations, payments, invoices, folio charges, approval requests and outstanding balances, clear review comments, and anonymize the reservation's audit rows
  - It connects as the `retention_job` database role, the only role the triggers let update append-only audit rows. V1 creates the role without a password and without `LOGIN`; giving it a login and grants is an operations step outside the migration, not done yet
  - Other `audit_logs` rows are archived after 1 year, and logs are deleted by Loki (7 and 30 days). Both depend on the logging stack, not on this job
- **Database backups**: not built. Hourly, kept up to 7 days, with one restore tested. Depends on the staging and production setup (Phase 0 Part 5, deferred)
- **No parameter values in database logs**: in staging and production (Neon), statement logging must not record bind parameter values. `email_outbox.params` holds raw booking codes, reset links and manage links until the email is sent or given up (Spec 02 AC-17, owner 2026-12-23; AC-35, owner 2026-12-24), so logged values would break "tokens never appear in logs". Check the Neon project's logging settings when staging is set up (Phase 0 Part 5)
- **Sentry must not receive guest tokens**: when Sentry is switched on, remove the `X-Manage-Token` header before events are sent, and test it. Its default list may not cover a custom header (review of Phase 1b Part 4, 2026-12-24). In the frontend, also remove the token from the page address (`#token=`) and from React Query keys and data (review of Part 5, 2026-12-24)
- **Real client IP at the API**: the rate limits count `getRemoteAddr()`. If the API sees a proxy's address there, all guests share one limit: 10 wrong manage links would block valid links for everyone for up to 15 minutes, and so would 30 history session starts for Open on the list. Check it when staging is set up (Phase 0 Part 5)
- **Script policy of the payment page**: the 1c policy allows inline scripts, so it protects little against an injected script. Review nonces for `/book/payment` before real cards are taken (Spec 03 decision 2, owner 2026-12-25)
- **Stripe webhook endpoint version**: create the staging and production endpoints with API version `2026-12-16.endive`, the one the SDK reads, and check it again at every `stripe-java` update. With another version the guest is charged, the app answers 500 and no booking is made (seen locally, 2026-12-25)
- **Phase 2a needs 2b**: 2a adds the job that turns Approved bookings without check-in into No Shows, but check-in arrives in 2b. With 2a alone, every Approved booking is closed and refunded at the end of its check-in date. Release both together (Spec 06, owner 2026-12-26)
- **Failed and orphan refunds need a reader**: until Phase 2 adds the staff feed rows, a failed refund shows only as an error in the log, and an orphan refund only in the log and the audit log (Spec 03 decision 5, owner 2026-12-25)
- Open: the phase for each. Ask the owner, because S14 is locked and no document places them

## Architecture Decisions

- Design page decisions (owner, 2026-12-05):
  - Payment status is derived, not stored: Unpaid blue, Partially paid yellow, Paid green, Refunded grey, Outstanding red (`ui-context.md`)
  - Every non-auth page uses the `--auth-*` palette and Manrope; charts are SVG, not Recharts (`ui-context.md`)
  - Exception: the homepage follows `design/homepage/` with the `--gilt-*` palette, scoped to the homepage wrapper. It adds About, Amenities, "Find your room" and the closing call to action; no newsletter (`ui-context.md`)
  - Record payment cannot exceed the balance owed; the server must refuse it too
  - No currency conversion: company revenue is totalled per currency, and money reports are per branch
  - Closing a branch cancels future reservations, refunds everything paid automatically and emails each guest. It is refused while guests are checked in
  - A new legal document version must be higher than the live one, with an effective date of today or later
  - Staff Reactivate is allowed for Suspended accounts only; Deactivated stays final
  - `/manage` shows checked in and checked out as a stage next to Approved, so the guest sees why actions are disabled

- Guests have no accounts; staff only. Guests use private token links (keeps booking simple, avoids password handling)
- Cancel only, never delete (keeps a complete history for audit and refunds)
- Room types are per branch; theme is part of the room type
- Reservation always starts Pending; a receptionist assigns the room (separates payment from room assignment)
- Card booking: save a checkout intent first, create the reservation after the payment webhook (a successful payment can always become a reservation; abandoned payments leave nothing)
- Availability tracked per room type per night with guarded counter updates, plus an exclusion constraint per room (prevents double booking under load)
- No cancellation, late-cancellation or no-show fees; all refunds are automatic (simpler rules, no approvers)
- No-show cutoff is the end of the check-in date in branch timezone; Pending reservations expire at the same moment
- Date changes: guests cannot change; a Receptionist can change twice, then a Supervisor must allow it with a reason
- Check-in needs the "ID verified?" button first (records who checked the ID and the document type)
- Pay-after-checkout email code: at most 3 code requests per intent in 15 minutes and 5 wrong guesses per code, counted in the database so checkout never depends on Redis
- A goodwill refund or room-type change request is never decided by the employee who made it
- Frontend forwards `/api/*` so cookies stay first-party; NGINX trusts the real-client-IP header only with a shared secret
- Sign-in events go to Loki only; the database keeps `last_login_at`
- Self-hosted GitHub runner on the Oracle server; staging exists on the same server
- `proxy.ts` replaces `middleware.ts`; PDF only for reports
- Phase 0 decisions (2026-11-26):
  - Sign-in lock window is counted from the first failure: `employees.first_failed_login_at`, added by V2 in Part 3a (owner approved this schema change; schema file updated)
  - Staging is set up in Phase 0 after Parts 1 to 4, with NGINX limited to TLS, routing and trusted client IP
  - Sign-in rate-limit counts use Bucket4j in memory behind an interface, moving to Redis later
  - Forgot password: 3 requests per 15 minutes per email, and 5 per 15 minutes per IP. Known and unknown emails get the same response. Added to S08 on 2026-11-27
  - API docs (springdoc) are for the owner only (2026-11-27). Enforced by turning them off in staging and production (PR #17); in dev they are open without sign-in on the owner's machine (decided 2026-11-29)
  - Swagger UI is left out of normal builds (owner, 2026-12-05): the app depends on `springdoc-openapi-starter-webmvc-api`, and the UI comes only with the local Maven profile `-Pswagger-ui`. Reason: CVE-2026-144292 (CVSS 10) in DOMPurify 3.4.17 inside the `swagger-ui` webjar failed the dependency scan, and no swagger-ui release had DOMPurify 3.5.0 yet. Merged as backend PR #26 (branch `chore/swagger-ui-dev-only`)
  - Request ID: keep an incoming `X-Request-Id` only if it matches `[A-Za-z0-9-]{1,64}`, otherwise generate a UUID (2026-11-29). Superseded 2026-11-30: always a new UUID, incoming value ignored
  - Neon: apply V1 to both branches, staging first (2026-11-29)
  - Sign-in shows suspended or deactivated status only after a correct password. A Pending account has no password, so it gets the generic error (narrowed by the Part 3 decisions below)
  - Frontend layout: routes in `app/`, feature code in `features/<name>/`
  - CI uses GitHub-hosted runners until the Oracle self-hosted runner exists (temporary departure from S12)
- Phase 0 Part 3 decisions (owner, 2026-12-01):
  - A locked account always gets the generic `INVALID_CREDENTIALS`, whether or not the password is right, so guesses during a lock learn nothing. Attempts during a lock are not counted and do not move the lock. The sign-in page's generic message mentions that the account may be locked after too many attempts (replaces "locked shown only after a correct password", changed after review on 2026-12-01)
  - Every request reloads the employee (status, role, branch); a 15-minute stale token is not accepted
  - A refresh-token family ends 7 days after sign-in; rotation never extends it
  - Another branch's record returns 404
  - Suspended and deactivated accounts get the same error (`ACCOUNT_NOT_ACTIVE`), only after a correct password
  - No grace window for refresh reuse; the frontend sends one refresh at a time (one shared promise per tab, `navigator.locks` across tabs)
  - Cookies: `__Host-` access cookie at Path=/, `__Secure-` refresh cookie at `/api/v1/auth/session`, SameSite Strict, always Secure, no Domain. New CSRF token after sign-in. JWT HS256 with issuer, audience, `exp` and `nbf` checked. BCrypt cost 12
  - After the docs sync (owner, 2026-12-01): a Pending account always gets `INVALID_CREDENTIALS`, even with a password hash; a password over 64 characters at sign-in gets 400 `VALIDATION_FAILED` (it reveals nothing about the account; since Part 4b any password outside the full rule, 8 to 64 characters and at most 72 bytes, gets it); sign-out without cookies returns 204 (signing out is always safe to repeat); the 403 for an unknown `Origin` stays a plain CORS body, a documented exception to RFC 7807 (no browser page from another origin can read it)
  - Role placeholder pages use strict matching (owner, 2026-12-02): a signed-in person who opens another role's page is sent to their own, even a Manager opening the Supervisor page. Revisit when the real dashboards exist
  - Frontend is part of Part 3: a base with a temporary landing page, then the sign-in page. No locale prefix in URLs, English messages only for now, placeholder role pages after sign-in, forgot-password link hidden until Part 4
- Phase 0 Part 4 decisions (owner, 2026-12-03). Split: 4a backend email outbox, 4b backend passwords and seed, 4c frontend (same branch name as 4b, merge the backend first). Invite and resend endpoints stay in Phase 3. No schema change:
  - The first Super Admin is created by one backend command, off by default, that takes the email. Running it again sends a new link while the account is `PENDING`, and is refused otherwise
  - Email retries wait 1 minute, 10 minutes, 1 hour, then 24 hours (5 attempts). An email whose link has already expired is not sent. The `EMAIL_FAILED` alert to a Super Admin is built later
  - An expired, used or revoked link gets one error code, `TOKEN_INVALID`, and one message that fits invitations and resets, shown after the password is submitted
  - The token is in the URL fragment (`/staff/set-password#token=`), so it never reaches a server log
  - Audit actor: the employee for `INVITATION_ACCEPTED` and `PASSWORD_RESET_COMPLETED`, `SYSTEM` for the seed invitation
  - Forgot password is its own page, `/staff/forgot-password`, linked from `/staff/login` (owner, 2026-12-03; first decided as a state inside `/staff/login`). The only strength hint is the 8 to 64 character rule
  - At submit, an invitation needs a `PENDING` account and a reset needs an `ACTIVE` one; otherwise `TOKEN_INVALID`
  - After a password is set, the page ends any session already open in that browser, then loads `/staff/login` (owner, 2026-12-06, after the Part 4c audit). Reason: on a shared PC, `/staff/login` would otherwise send the new person to the signed-in person's dashboard. Still no automatic sign-in
- Phase 0 Part 5 decisions (owner, 2026-12-08, from `/architect`). Split: 5a server and edge (backend image, Oracle server, NGINX and TLS, staging Compose and env file, Brevo), 5b CI/CD (self-hosted runner, deploy to staging on merge to `main`, pinned actions in both repos), 5c frontend on staging (`/api/*` forwarding with the client IP header and secret, HSTS check). Build 5a first:
  - The nonce-based CSP is not part of Part 5; it is designed before the Phase 1 guest pages go live (see Open Questions, L-1)
  - Staging frontend address: the stable Vercel alias of the `main` branch (`<project>-git-main-<scope>.vercel.app`) goes in `APP_FRONTEND_URL` and `APP_CORS_ALLOWED_ORIGINS`. Previews of other branches get 403 on POST against staging, which is accepted. Vercel Deployment Protection must be off for it, or bypassed, for the smoke test
  - Vercel production branch is `release`, set when the Vercel project is created (no Vercel project exists yet). `main` deploys as a preview, which is staging. At each release tag, move `release` to the tag (`git push origin <tag>^{commit}:release`). Reason: matches S12 (production on a release tag) and the backend-first order
  - The backend keeps `app.client-ip.shared-secret` although NGINX checks the secret and no backend code reads it yet
  - GitHub Actions are pinned to full commit IDs in both repos
  - Request ID: the 2026-11-30 decision stays (the API always makes a new UUID and ignores an incoming `X-Request-Id`). NGINX logs its own `$request_id` and the API's ID (`$upstream_http_x_request_id`) on the same access-log line, so the two can be joined. No backend change
  - The backend image is built from a Dockerfile in `hotel-reservation/` (Oracle is ARM, so build it on the server's runner)
- Phase 0 Part 5 deferred (owner, 2026-12-13), because the Oracle Cloud account cannot be set up yet. Render is not used as a stand-in. Phase 1 is built locally meanwhile, with Stripe webhooks forwarded by the Stripe CLI. This replaces "staging is set up in Phase 0 after Parts 1 to 4" (2026-11-26). Part 5 must be done before Phase 1 counts as finished and before any real guest uses the system. The Part 5 decisions above still apply
- Phase 1 decisions (owner, 2026-12-13, from `/architect`):
  - Phase 1 also covers Scope 9, 13 and 15, which S14 gave no phase. It is built in five parts, 1a to 1e (see Next Up). Pay after checkout comes before card payment, so the room claim is proven before Stripe is added
  - Reviews (Scope 18) are built in Phase 5. Until then the guest pages show no ratings or reviews
  - Demo branches, rooms and taxes come from a separate Flyway seed for dev and staging only. Production starts empty, because legal versions and branches with reservations can never be removed
  - Guests are one number, and everyone counts as an adult (`children = 0`), because the docs define no child age. So `exempt_children` has no effect on online bookings
  - The Next.js server reads public data directly from the backend, uncached for now. Everything else stays on `/api/*` (`code-standards.md`)
  - Search returns sold-out room types too, greyed out on the page (S04)
  - The page script policy (CSP, Open Questions L-1) is designed in 1c, because Stripe must be allowed
  - If a night has more bookings than rooms, the inventory job lowers `total_rooms` to `booked_rooms` and logs an error (owner, 2026-12-14). Keeping the old value, as Spec 01 first said, would leave rooms on sale that do not exist
  - A price quote for sold-out dates answers 200 with the full price and `available` false (owner, 2026-12-14). Sold out is a valid answer to a question; 409 is kept for a booking that loses the last room (1b)
  - Refused stays use one stable code each, all 400 (owner, 2026-12-14): `STAY_DATES_INVALID`, `CHECK_IN_PAST`, `CHECK_IN_TOO_FAR`, `STAY_TOO_LONG`, `TOO_MANY_GUESTS`. The guest needs a different fix for each, and 1b reuses them
  - Parts 4 and 5 of Phase 1a (owner, 2026-12-14): Part 4 is the search bar and `/rooms`, Part 5 the room page and the homepage. Each part leaves a working site
  - The theme dropdown has "All themes", but Standard stays the default everywhere (owner, 2026-12-14). Scope 4 sets the default; without the extra choice a guest could not see every theme in one search
  - The guest dropdown stops at the largest room of the chosen branch, worked out by the Next.js server from the room type list (owner, 2026-12-14). No endpoint returns the number, and `branches` cannot depend on `rooms`
  - When the backend is down, the homepage keeps its fixed content with one message in place of the search bar; `/rooms` and the room page show an error state (owner, 2026-12-14). A short backend restart must not take down the front page
  - The demo seed gets a Kyoto room type with no rooms, so one type is always sold out (owner, 2026-12-14). The demo data has no bookings, and the pages need a real sold-out answer to test
- Phase 1b decisions (owner, 2026-12-20, from `/architect`; `docs/specs/02-booking-without-card/index.md`):
  - Booking flow in four steps: create intent, new code, verify, then status and a separate `POST` claim of the manage link. Verify never returns the token. Reason: one hand-off path for pay after checkout and cards (1c), and a `GET` cannot spend the one-time link
  - Legal text lives in the backend, one JSON file per version and language. The app refuses to start if a file's SHA-256 differs from `content_hash`. Reason: text, stored copy and hash stay in one repo, and old versions stay readable
  - Legal version rows: the demo seed loads `0.1` in dev and staging; production gets rows only after the owner approves the text. The booking request sends the three version ids the page showed, and a stale id is refused (409 `LEGAL_VERSION_CHANGED`)
  - The outstanding balance and unpaid limit checks run at submit, not on email entry (departs from S04 page 4). Reason: an email-entry endpoint lets anyone probe a stranger's debts cheaply
  - Booking rate limits per 15 minutes, in memory like sign-in: create intent 3 per email and 10 per IP; verify 10 per IP and email together; manage page 10 wrong links per IP (valid links are never counted); new code uses the database cap only
  - The manage page loads its data from the browser through `/api/*`, so the backend sees each guest's own IP
  - Reservation number: `<branch code>-<booking date yyMMdd, branch timezone>-<4 random characters>`, without `0 O 1 I L`, retried on a clash
  - The reservation uses the price frozen on the intent. At verify the rules are checked again (stay dates, branch, pay after checkout still on, balance, limit), with a Postgres advisory lock per email
  - If pay after checkout is turned off between the two steps, the booking is refused: every condition is checked when the reservation is created
  - Checkout intent cleanup runs hourly, not daily (schema file and privacy draft updated). Reason: abandoned guest details live 24 to 25 hours, not up to 48
  - The confirmed page shows no booking data: it claims the link and redirects to `/manage/[token]?new=1`. In 1b the manage page is view only; Cancel, Pay balance and Invoice say "not available yet", and history and review are hidden
  - Code and confirmation emails use the existing outbox (up to 30 seconds)
- Phase 1b Part 4 decisions (owner, 2026-12-24, from `/architect`; Spec 02 AC-35 to AC-40 and AC-48):
  - `GET /manage/booking` reads the token from the `X-Manage-Token` header and returns only the AC-36 fields. Assigned room, stay stage and charges come with the features that create them. Reason: in 1b they would always be empty
  - A manage link still works after its branch or room type becomes `INACTIVE`. Reason: a closed branch keeps its reservations, and the guest must still see the booking
  - A missing, empty or malformed token counts as a wrong link: the same 404, and one of the 10 attempts. While an IP is blocked, valid links from it are refused too
  - A token header with control characters keeps its 400 `BAD_REQUEST`, not counted as a wrong link (audit 11 L-2; AC-37 and AC-39 reworded). Reason: a real token never holds them and the answer reveals nothing. Part 5: a damaged link can cause this 400, so the manage page should show its wrong link state for it
  - The emailed manage link may sit raw in `email_outbox.params` until the email is sent or given up (AC-35 reworded). Reason: the outbox needs the link to write the email, and creating the token at send time adds failure cases to the booking flow. Look at it again in 1d, when the link can cancel a booking
- Phase 1b Parts 5 and 6 decisions (owner, 2026-12-24, from `/architect`; Spec 02 AC-41 to AC-47 and AC-49 to AC-57):
  - The manage link is `/manage#token=<token>`, and the page is `/manage`. Departs from S04 page 7 (`/manage/[token]`). Reason: a path reaches the frontend host on every page load and would put raw tokens in its request logs; a fragment reaches no server, as for staff set-password. The backend's emailed link changes with it. It does not fix browser history or email click tracking
  - The banner flag sits in the fragment too (`&new=1`), and the page removes it after reading. Reason: one parser, a fully static page, no banner on a reload
  - `/manage` and the confirmed page are static, and their problems are states the browser draws (HTTP 200, `noindex`). Only an unknown room type on `/book` stays a real 404. This settles the 2026-12-05 open question for these two pages
  - Card options on `/book` are visible, not selectable and say "not available yet" until 1c. Pay after checkout is preselected where offered; a branch without it shows one message and the button is off. Reason: no guest fills the form to reach a dead end (replaced by 1c: every offered option can be chosen, pay in full first)
  - The phone is one field in E.164: the guest types `+` and the country code, and the form removes separators. Reason: no browser API gives calling codes, and a dropdown needs a data table or a new dependency
  - Idempotency key on `/book`: a repeat submit with unchanged values reuses the key; a changed value, a refused verify or "Start again" makes a new one. Reason: for a reused key the backend returns the first intent, with the first guest details
  - A rule refusal at verify closes the code dialog, and `/book` reacts as for the same code at step 1
  - Page texts state no S08 number (code life, unpaid limit, link life). The code length is one frontend constant, and wait times come from `Retry-After`. Reason: no endpoint returns these settings
  - Browser tests: every state mocks the browser's `/api/v1` calls; one separate spec runs the whole flow for real with a new email and the code from Mailpit, and leaves one booking per run
- Phase 2 and 2a decisions (owner, 2026-12-26, from `/architect`; all 12 are in `docs/specs/06-queue-and-rooms.md`):
  - Phase 2 is built in five parts, 2a to 2e. Invoice and receipt PDFs and the check-in reminder stay in Phase 5; voiding charges (38) and room-type changes (40) stay in Phase 3; the Supervisor override (41) moves to 2e. Reason: each part needs the one before it, and S14 does not place 41
  - Staff notices: routine ones go to every active employee of the branch except the person who acted; failed refunds and failed emails about a reservation also go to Super Admins; problems with no known branch go to Super Admins only. Reason: no document names the recipients
  - Desk sections show no sample data from 2a on; unbuilt ones say "not available yet", and other sample sections get a "Sample data" label. Reason: real and invented guests must not look the same
  - Release room: before check-in, staff can free an assigned room with a reason, and the booking returns to Pending. No guest email, no money, not a date change. New audit action `ROOM_RELEASED`. Reason: the rules tell staff to move a booking off a room, but named no action
  - Staff search sends its text in a request body, and notices store the reservation number only. Reason: guest names and emails stay out of server logs and out of rows that anonymizing does not reach
  - Desk endpoints work on one branch at a time; a Super Admin must name it
  - Rooms in a building that is not `ACTIVE` are neither assigned nor sold. The schema file's inventory query is updated; the code follows in 2a Part 1. Reason: guests could otherwise pay for rooms staff can never assign. Closes the open question of 2026-12-14
  - A failed card refund is repeated as a new refund to the same card (2a). In 2c staff can also record its return by cash or bank transfer, with a migration that relaxes the `check_refund` trigger for that case only. Reason: a closed card can never receive the money
- Phase 1e decisions (owner, 2026-12-26, from `/architect`; all six are in `docs/specs/05-booking-history.md`):
  - A history session opens the three manage endpoints through `X-History-Session` plus `X-Booking-Number`, in place of `X-Manage-Token`. Reason: cancel, payment and the view stay written once; the reservation number alone still opens nothing
  - The history link is `/history/bookings#token=<token>`, and `/history/[token]` is deleted. Departs from S04 page 8. Reason: a path would put raw tokens in the frontend host's request logs, as for the manage link
  - No email goes to an address with no bookings; the answer is the same either way. Reason: the form must not mail any address a stranger types
  - Values S08 does not give: 3 link requests per email and 5 per IP in 15 minutes; a history session lasts a fixed 30 minutes, not extended by use; wrong history links and sessions share the 10 wrong links per IP with manage links. Added with the review fixes (2026-12-26): 30 session starts per IP in 15 minutes
  - The list returns no email address, newest check-in first, in pages of 20 (maximum 50)
  - An unknown, expired, revoked or other-purpose history token gets the same 404, so no page text names a number of days; only the email does
- Phase 1d decisions (owner, 2026-12-25, from `/architect`; all five are in `docs/specs/04-cancel-and-pay-balance.md`):
  - A booking has at most one open balance payment, saved as a `PENDING` row in `payments` and reused by a reload or a second tab. Reason: Stripe's idempotency key can expire after 24 hours, and an old tab could then pay twice
  - The balance can be paid online until check-out, in full only. S08 wins over S04, which shows the button only before check-in. After check-out the guest pays at the hotel
  - Cancelling wins over an open payment: the server closes the payment at Stripe first, then cancels. A charge that already went through, or that succeeds because Stripe did not answer, is refunded automatically
  - The balance is paid on its own page, `/manage/payment`, with the token in the tab's session storage. Reason: the private link can cancel a booking, and Stripe's script can read the address of the page it runs on
  - The emailed manage link may stay in `email_outbox.params` until the email is sent or given up. Looked at again as planned in 1b, and kept. Reason: the exposure is short, and a refund only goes back to the original card
- Phase 1c decisions (owner, 2026-12-25, from `/architect`; all 13 are in `docs/specs/03-card-payment.md`):
  - Refunds of a reservation are saved as `PENDING` in the transaction that causes them, and a ShedLock job sends them to Stripe. Reason: the booking record survives a Stripe outage, and 1d reuses the job. A payment with no checkout intent is refunded inside the webhook request, because the schema gives it no row
  - One script policy (CSP) for all pages, without nonces, with Stripe's hosts and `'unsafe-inline'` scripts. Reason: nonces do not work with `cacheComponents: true`. Settles the choice left open in L-1
  - Start payment is its own endpoint, `POST /checkout-intents/{id}/payment`, called on every load of the payment page. Reason: a reload during 3-D Secure keeps the same payment, and the client secret is stored nowhere
  - The checkout status gets a third API value, `ROOM_UNAVAILABLE`, with no manage link. The database column does not change. Changes Spec 02 AC-32 when Part 3 merges
  - Staff feed notices for failed and orphan refunds wait for Phase 2; 1c logs and audits them. A temporary exception to schema section 7
  - A paid booking that a stay rule now refuses follows the room-gone path. An expired intent whose row still exists is booked. A mismatch of payment id, amount or currency is refunded as an orphan
  - Payment status comes from succeeded payments and succeeded refunds, ignoring disputed ones (formula in Spec 03). Partially refunded uses the grey chip
  - 1c handles `payment_intent.succeeded`, `refund.updated` and `refund.failed`. Dispute events wait for Phase 3
  - A refund can be completed by Stripe's answer to the create call as well as by the webhook. The schema names only the webhook
  - A refund that Stripe refuses for good becomes `FAILED` with its `failure_code`, an error is logged, and the job stops sending it. An outage only delays it. Reason: repeating a refused refund every 30 seconds never succeeds
  - The backend holds all three Stripe keys and returns the publishable key to the page. Reason: one place for the keys and no build-time variable in the frontend
  - Payment Element with cards only and no wallets. New frontend dependency: `@stripe/stripe-js`
- Phase 1b Part 1 decisions (owner, 2026-12-20), where Spec 02 is silent:
  - D1: the API names a document by its enum name (`/legal-documents/TERMS_OF_SERVICE`, exact match, anything else is 404). The page slugs stay `terms`, `privacy`, `cancellation`, mapped in one place in the frontend
  - D3: the startup hash check runs before the web server starts listening (a `SmartInitializingSingleton`, changed from an `ApplicationRunner`). Reason: with the runner the port answered for about 170 ms before a bad file stopped the app
  - D4: each checked text is cached in memory, keyed by file path and stored hash; a failed read is not cached. Reason: rows are append-only and the files ship inside the app, so a checked text cannot change while it runs. A row naming the same file with another hash is still checked and refused
  - D9: AC-5 covers the guest legal page only. The mock versions in the staff admin legal section stay until the Phase 4 publish page
  - D10 (2026-12-20): until production has legal version rows, `/legal/[doc]` for a known document shows its tabs and a "not published yet" notice with a link to Privacy requests, instead of a 404. Unknown slugs stay 404. Frontend only (branch `feature/3-legal-unpublished`, merged in PR #34). Reason: the footer, auth-page and `/book` links must not lead to a not-found page. This closes the open question about production links
  - D11 (2026-12-20): the legal text `1.0` is loaded only by the dev and staging demo seed (`db/demo/R__demo_legal.sql`), not by a versioned migration. Reason: a `V3` in `db/migration` would put 3 rows in every test database (rows cannot be deleted, and the legal tests assume an empty table) and would load the text into production on first deploy, which the Before production gates forbid. The production `V3` is written later from the same files and hashes. `1.0` is the owner's answers with made-up company details; cancellation `1.0` has the same bytes as `0.1`. The backend reader now refuses a table whose rows do not match its columns, as the frontend already did

## Session Notes

- The documentation file is the source of truth. These context files summarize it
- Build order: core booking flow first, monitoring stack last
- Solo project, one-month timeline
- PRs are squash-merged, so start every branch from the latest `main`. A branch stacked on an unmerged branch keeps the pre-squash commits, and after the squash merge Git can keep both the old and the moved copies of files (2026-11-29, PR #14)
