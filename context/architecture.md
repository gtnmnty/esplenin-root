# Architecture Context

Source: Esplenin Hotel Project Documentation v0.4 (S05, S06, S07, S08, S09, S12). Numbers and limits live in S08 Default Values.

## Stack

| Layer | Technology | Role |
| --- | --- | --- |
| Backend | Spring Boot 4.1.x, Java 21 | All business rules, security checks, payment logic, background jobs |
| Frontend | Next.js 16.x + TypeScript, Node 24 | All pages, role route guards (`proxy.ts`), forwards `/api/*` to the backend |
| UI | Tailwind CSS + shadcn/ui, Recharts | Styling, components, dashboard charts |
| Database | PostgreSQL 18 on Neon | Data, including checkout intents |
| ORM / migrations | Spring Data JPA (Hibernate) + Flyway | Data access; schema changes only through migrations |
| Auth | Spring Security + jjwt, salted BCrypt | Staff sign-in, RBAC, JWT access + rotating refresh tokens |
| Payments | Stripe (test mode) | Cards, refunds, disputes, webhooks |
| Images | Cloudinary | Room photos (public), bank transfer receipts (private) |
| Cache / limits | Redis 8.2.x, Caffeine, Bucket4j + Resilience4j | Shared cache, rate-limit counters, local cache, circuit breaker |
| Edge | NGINX on Oracle | TLS, load balancer, first rate limit, static/public cache |
| Email | Spring Boot Mail + Thymeleaf; Mailpit (dev), Brevo (staging/prod) | Queued, retried, localized emails |
| Jobs | Spring `@Scheduled` + ShedLock + `@Async` | One instance runs each job. Each job has a scheduler thread of its own (pool of 6), so one that waits for Stripe holds up no other; add a thread with every new job |
| Mapping / docs | MapStruct, Lombok, springdoc-openapi | DTO mapping, boilerplate, OpenAPI JSON (Swagger UI only with the local `swagger-ui` Maven profile) |
| Frontend data | TanStack Query, React Hook Form + Zod, next-intl | Fetching, forms, translations |
| PDF | OpenPDF / Flying Saucer | Invoices, receipts, reports (PDF only) |
| Observability | Micrometer, Prometheus, Grafana, Logback JSON, Alloy, Loki, Sentry/GlitchTip, Uptime Kuma | Build last |
| Testing | JUnit 5, Mockito, Testcontainers, Vitest, Playwright, k6 | Unit, integration, E2E, load |
| CI/CD | GitHub Actions, self-hosted runner on Oracle, Docker Compose | Build, test, deploy |
| Hosting | Vercel Hobby (frontend), Oracle Always Free (backend, NGINX, Redis), Neon | Non-commercial / free tiers |

## System Boundaries

Request path: Browser → Vercel (Next.js) → `/api/*` forwarded with real client IP header + shared secret → NGINX → Spring Boot API → Neon, Redis, Stripe, Cloudinary, SMTP. Stripe webhooks go Stripe → NGINX → API. Public, read-only data for the guest pages (Phase 1a on) is read by the Next.js server directly from the API, without the browser.

Backend, one package per feature area (controller → service → repository):
- `auth` — sign-in, refresh, invitations, password reset, guest tokens
- `branches` — branches, buildings, branch settings, tax rules
- `rooms` — rooms, room types, themes, amenities, blocks, cleaning
- `availability` — nightly room-type inventory counters, search, price quote
- `reservations` — checkout intents, reservations, changes, no-show, cancellation
- `payments` — Stripe, webhooks, staff-recorded payments, refunds, disputes
- `billing` — folio, charges, invoices, outstanding balances
- `notifications` — email outbox, in-app alerts
- `reports` — dashboards, PDF reports
- `audit` — append-only audit log
- `admin` — global settings, master lists, legal versions, data requests

Table owners (decided 2026-11-28). Each package keeps its entities in `models/entity/` and its enums in `models/enums/`; base classes and enums used by several features live in `common/models/`. Other packages reach these tables only through the owner's service. Where a call would close a circle between two packages, the lower one publishes an event and the higher one handles it with `@EventListener` in the same transaction (`reservations/ReservationProblemListener`).

| Package | Tables |
| --- | --- |
| `auth` | employees, verification_tokens, refresh_tokens, guest_tokens |
| `branches` | branches, buildings, tax_rules, system_settings |
| `rooms` | themes, room_types, rooms, room_blocks, amenities, room_type_amenities, room_images, room_type_translations, theme_translations, amenity_translations |
| `availability` | room_type_inventory |
| `reservations` | reservations, reservation_nights, reservation_tax_lines, checkout_intents, approval_requests, reviews |
| `payments` | payments, payment_disputes, processed_webhook_events |
| `billing` | folio_charges, invoices, invoice_counters, outstanding_balances |
| `notifications` | notifications, email_outbox |
| `audit` | audit_logs |
| `admin` | legal_document_versions, marketing_consents, data_requests |

`shedlock` has no entity (ShedLock manages it). Entities reference other rows by plain `UUID` fields only, with no JPA associations or cascades. A `jsonb` column is mapped with `@JdbcTypeCode(SqlTypes.JSON)`, for example the email parameters and `folio_charges.tax_lines` (the taxes a charge was added with, `V6`).

Frontend (Next.js App Router) route groups: public guest pages, `/staff/*`, `/admin`.

## Storage Model

- **PostgreSQL (Neon)**: all business data, checkout intents (deleted after completion or 24 h), audit log, outbox. App uses the pooled connection; Flyway uses the direct connection
- **Cloudinary**: room photos (public). Bank transfer receipts are private, referenced by public id only, opened with short-lived signed links. `payments/CloudinaryClientGateway` is the only caller; the browser never sends a file to Cloudinary itself
- **Redis**: shared cache, rate-limit counters, short-lived data. Checkout must not depend on it. The rate limits built so far (sign-in, forgot password, booking, manage and history) are in memory per instance until they move to Redis
- **Loki (via Logback JSON + Alloy)**: sign-in events, kept 30 days. The database keeps only `last_login_at`
- **Stripe**: card data. It never reaches our servers

Schema lives in `hotel_schema_v4.1.md` (39 tables), written to follow v0.3 plus the v4.1 review fixes. The project documentation v0.4 matches it. If they ever differ on tables or columns, the schema file wins. Do not change it until Monty says go.

## Auth and Access Model

- Staff sign in with email + password (BCrypt cost 12). 15-minute JWT access token (HS256 only; issuer, audience, `exp` and `nbf` checked), 7-day rotating refresh token (stored hashed, reuse ends the session family with no grace window). The family ends 7 days after sign-in; rotation never extends it
- Cookies: `__Host-access` (Path=/) and `__Secure-refresh` (Path=`/api/v1/auth`, so sign-in gets it too and ends the session the browser had, also after the access token expired); both httpOnly, always Secure, no Domain, SameSite Strict (`COOKIE_SAMESITE`, Strict or Lax)
- Endpoints: `GET /api/v1/auth/csrf`, `POST /api/v1/auth/sign-in`, `POST /api/v1/auth/session/refresh`, `POST /api/v1/auth/session/sign-out`, `GET /api/v1/auth/me`, `POST /api/v1/auth/forgot-password`, `POST /api/v1/auth/set-password`. Spring's default `/logout` is disabled
- Every request reloads the employee (status, role, branch) and checks that the session family is still active, so suspension, sign-out and refresh reuse end access at once
- 5 failed sign-ins within 15 minutes of the first failure (`employees.first_failed_login_at`) lock the account for 30 minutes; a password reset does not clear it. Attempts during a lock are not counted and do not move it. Sign-in is also limited, each in 15 minutes, to 5 attempts per IP + email and 5 per IP for all emails together, successful sign-ins included (429 `TOO_MANY_REQUESTS` with `Retry-After`; Bucket4j in memory for now, bounded by Caffeine)
- Sign-in errors: unknown email, wrong password, Pending and locked accounts all get `INVALID_CREDENTIALS` (401). Suspended or deactivated get `ACCOUNT_NOT_ACTIVE` (403), only after a correct password
- Staff accounts are created by invitation: one-time link, 48 h, token used up when the password is submitted (not on page load). Password reset link: 10 minutes. Password 8 to 64 characters and at most 72 UTF-8 bytes; sign-in applies the same rule and refuses a password outside it with 400 `VALIDATION_FAILED`
- Forgot password always answers 202, for known and unknown emails; only an `ACTIVE` account gets a link. Limits: 3 requests per email and 5 per IP every 15 minutes (429 `TOO_MANY_REQUESTS` with `Retry-After`). The IP is counted first, so a blocked IP uses up no requests of the emails it names
- Set password checks the link before it hashes the password: hashing is slow, and anyone can call the endpoint
- Set password serves invitations and resets (204). An invitation needs a `PENDING` account and activates it; a reset needs an `ACTIVE` one and ends all its sessions. A link that is expired, used or revoked, or an account in the wrong state, gets 400 `TOKEN_INVALID`. A new link revokes the old one and cancels its waiting email in the same transaction. The token is in the URL fragment (`/staff/set-password#token=`)
- Branch Manager invites only Receptionists and Supervisors of their own branch. Only a Super Admin invites Managers or Super Admins. The first Super Admin comes from a backend command that runs only when `app.seed.super-admin-email` is set; it can run again while the account is `PENDING` and is refused for any other account
- Lock order in `auth/`: the employee row first, then its refresh, invitation or reset tokens (`SessionService.lockToken`, `PasswordService.setPassword`). With the token first, a session or link can outlive the action that ends it, or two requests deadlock (Spec 12 AC-19). Sign-in compares the password hash again under that lock
- Staff accounts (Spec 12, Part 1): `POST /api/v1/staff/employees/search`, `POST /api/v1/staff/employees` and `POST /api/v1/staff/employees/{id}/resend-invitation` (`auth/StaffAccountService`), for Managers and Super Admins. A Manager reaches the Receptionists and Supervisors of their own branch; any other account is 404. The own account is checked first: 403 `OWN_ACCOUNT`. An address that has an account in any status is 409 `EMAIL_ALREADY_USED`. A resend works only while the account is `PENDING` (409 `ACCOUNT_CHANGED`) and once a minute (`app.auth.invitation-resend-cooldown`, 429 with `Retry-After`), counted under the employee row lock. Inviting and resending lock the acting account too and check it again: a person who lost their access meanwhile gets 401. The invitation email does not hold the typed name, and an address with spaces or invisible characters is 400
- Staff accounts (Spec 12, Part 2): `POST /api/v1/staff/employees/{id}/edit`, `/suspend` (with an optional reason, kept in the audit entry), `/reactivate` and `/deactivate`. An edit sends every value plus the values the manager saw (`seen`); another value now is 409 `ACCOUNT_CHANGED`, and so is an action on a status it does not work on. The email changes only while the account is `PENDING`, and the new address gets a link at once. A new role or branch ends every session. Suspend and Deactivate end sessions, links and waiting emails; Reactivate brings none back. An edit writes one audit entry: role, branch and masked email with their values, name and phone only by field name
- Staff accounts (Spec 12, Part 3): one section, `features/manager/sections/staff.tsx`, serves the "Staff" page of a Manager, the "Staff" page of a branch for a Super Admin, and "Users". Its dialogs are in `staff-dialogs.tsx`, its calls in `features/manager/staff-api.ts`. After `ACCOUNT_CHANGED` on an edit, the fields that were not touched take the new values and the typed ones stay. Once a request got no answer, the dialog no longer says "Nothing was saved"
- Guests have no accounts: a private link with a long random token (hash stored, tied to one reservation, valid until 30 days after checkout). History uses a separate token, an emailed code and a short history session
- Booking history: `POST /api/v1/history/link` answers 202 for every address and emails a link only if it has bookings; an allowed request answers no sooner than 500 ms, so the time shows nothing either. The link (`/history/bookings#token=`) is tied to the email address and lasts 30 days. Asking for one ends nothing, so an address can have several live links (Spec 08)
- The history token goes to the API only in the `X-History-Token` header. It asks for a 6 digit code by email (`POST /api/v1/history/code`) and starts a session with that code (`POST /api/v1/history/session`), nothing else. The right code ends every other link and session of the address. A session lasts a fixed 30 minutes and lists the bookings (`GET /api/v1/history/bookings`). It also opens the manage endpoints with `X-History-Session` plus `X-Booking-Number`, only for a booking under its own address. If `X-Manage-Token` is sent, it alone decides
- History limits, each in 15 minutes: 3 link requests per email and 5 per IP, 30 session starts per IP, 3 codes per link. A code allows 5 wrong guesses, and 15 over all codes of a link end the link. Wrong history links, sessions and manage links share 10 attempts per IP. Every dead or wrong one gets the same 404
- The manage token is in the URL fragment (`/manage#token=`) and goes to the API only in the `X-Manage-Token` header. `/manage/payment` loads Stripe's script, so the token is not in its address: it waits in the tab's session storage and is removed when the guest goes back or finishes. A history session and its booking number are kept the same way (`/manage#session=&booking=`)
- A tab that has opened `/manage` or `/history/bookings` is marked in its session storage (a flag, never the token). From then on `/book` opens `/book/payment` with a full page load, so Back cannot put a private link beside Stripe's script
- Role and branch are checked on the server for every request. `proxy.ts` is a convenience only. Receptionist, Supervisor and Manager see only their own branch; Super Admin sees all. Another branch's record returns 404
- CSRF token/header on every state-changing request, sign-in included (`__Host-XSRF-TOKEN` cookie readable by JavaScript, sent back as `X-XSRF-TOKEN`). Only sign-in replaces the token; every other answer leaves it alone, because the staff pages send calls side by side. Refresh cookie limited to the session path; CORS limited to known origins (an unknown `Origin` gets 403)

## Invariants

1. A room type is never sold more than it has rooms: each night is claimed with a guarded update on `room_type_inventory`, in date order
2. Two reservations cannot hold the same room on overlapping dates (exclusion constraint on Pending and Approved). Assigning a room locks the reservation, then the room, always in this order
3. Reservations and payments are never deleted, only cancelled or voided. The audit log is append-only
4. The server calculates all prices, taxes, totals and refunds. Never trust the browser
5. Raw card numbers, expiry or CVV never appear in any form, log or column
6. A card reservation is created only after the payment succeeds. Booking details are saved in a checkout intent first. Pay-after-checkout creates the reservation only after the email code is accepted
7. Stripe webhooks: check signature, process each event once, idempotency keys on payment calls. If the room is gone or the intent is missing, refund automatically. The checkout clean-up books a paid intent whose event never came. A payment of which money was already returned, or that is disputed, is never booked
8. Money is whole minor units + currency code. Dates are branch-timezone dates. Timestamps are UTC. All cutoff logic uses the branch timezone
9. Taxes and prices are copied onto the reservation so old bookings never change
10. Tokens (invitation, reset, manage, history) are stored hashed, single-purpose, and never appear in logs, Sentry or PostHog (`/manage`, `/history` paths)
11. Database changes only through Flyway migrations, forward only
12. Every automatic refund needs no approver; goodwill refunds follow the Supervisor limit, then Manager / Super Admin. Nobody decides their own approval request
13. Every reservation starts as Pending. Statuses are Pending, Approved, Cancelled, No Show. Cancelled and No Show are final. Guest cancel, staff cancel, No Show and the overdue job close a booking through one path (`ReservationService.close`): it frees the remaining nights, refunds everything held, and tells the branch and the guest. The overdue job runs every 15 minutes; once the check-in date has ended in the branch, it marks an Approved booking without check-in No Show and cancels a Pending one
14. A booking has at most one open balance payment (a `PENDING` card row in `payments`), and it never counts as paid. Closing the booking wins over it: it is closed at Stripe first, with no transaction open, and a charge that still goes through is refunded automatically. A job settles the open payments of cancelled and no-show bookings
15. Every call to Stripe goes through one circuit breaker and one limit on calls at the same time (`payments/StripeClientGateway`). When it is open or full, callers get the normal 503 at once
16. A failed card refund is settled once: sent again while Stripe itself has failed none, or recorded as returned by cash or bank transfer. Stripe is asked first, so money already returned or a disputed payment is refused. Automatic refunds follow the same rule: once Stripe itself has failed a refund of a payment, the desk returns the rest and no new refund goes to that card (Spec 11 AC-42)
17. A record of a failed card refund returns at most what the hotel holds above the bill, before and after check-out, and only the amount staff confirmed. A cancelled or no-show booking has no bill, so all of it goes back (Spec 09 AC-29, Spec 11 AC-39)
18. Room types of an inactive theme are hidden and cannot be booked. Existing bookings keep their names
19. A changed stay (reschedule, modify, extend, early check-out) is priced and saved through one path (`reservations/StayChangeService`): kept nights keep their rate, added nights cost today's price, the booked taxes apply. The save takes the stay, the amounts and the room warning staff saw and refuses when any of them has changed (Spec 11 AC-10, AC-33, AC-34)
20. Only a Supervisor or higher corrects the email of a booking, and only of an open walk-in or phone booking. Every earlier manage link ends at once, and the old address is told (Spec 11 decision 5)
21. When a bill grows, or a refund record is corrected, and money is due, refunds that wait at the desk are canceled as far as the bill needs them (`ReservationService.keepFromWaitingRefunds`), newest first. Card refunds are not. A booking with money due is never shown as `PAID` (Spec 11 AC-37, AC-38, AC-41)
