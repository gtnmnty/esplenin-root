# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout

This folder holds one product in three parts. `hotel-reservation/` and `frontend/` are their own git repos. This root is also a git repo (remote: `gtnmnty/esplenin-root`) that tracks the context files, project skills and docs.

- `hotel-reservation/` — Spring Boot 4.1.3 backend (Java 21, Maven wrapper). Its own git repo.
- `frontend/` — Next.js 16.4.6 + React 19 + TypeScript app, pnpm. Its own git repo. Has its own `AGENTS.md`.
- `context/` — the project specification and working rules (`architecture.md`, `code-standards.md`, `ai-workflow-rules.md`, `project-overview.md`, `progress-tracker.md`, `test-cases.md`, `ui-context.md`). Read `architecture.md` and `code-standards.md` before designing anything.
- `refs/` — UI reference images (homepage, rooms, reservation summary, higher-role screens). Visual inspiration only; `context/ui-context.md` is the spec.
- `.claude/skills/` — project-local skills, run as slash commands (`/architect`, `/kickoff`, and others).

Current state: `db/migration/V1__init.sql` holds the 39 tables of schema v4.1, and every table except `shedlock` has a JPA entity and its enums. The base is the request ID filter, RFC 7807 error handling and a deny-by-default security filter chain. The backend features so far are staff sign-in (Phase 0 Part 3a, `auth/`: cookie JWT sessions, CSRF, the sign-in lock and rate limit, role hierarchy and the `CurrentStaff` branch helper), the email outbox (Part 4a, `notifications/`) and passwords (Part 4b: forgot password, set password and the first Super Admin command). No other backend feature exists yet. The frontend has working staff sign-in with the `proxy.ts` route guard, plus the guest and staff pages from the mockups, homepage included. Forgot password and set password call the backend too (Part 4c). Apart from sign-in and these two, the pages call no endpoint: they use sample data. `context/progress-tracker.md` has the latest status. Do not assume features exist because the docs describe them.

## Commands

### Backend (run from `hotel-reservation/`)

On Windows use `mvnw.cmd` in place of `./mvnw`.

- Start the app: `./mvnw spring-boot:run` (dev profile is the default)
- Start with Swagger UI: `./mvnw spring-boot:run -Pswagger-ui` (local only; builds without the profile ship no Swagger UI, and `/v3/api-docs` still works in dev)
- Build and run all tests: `./mvnw verify`
- Run one test class: `./mvnw test -Dtest=HotelReservationApplicationTests`
- Run one test method: `./mvnw test -Dtest=HotelReservationApplicationTests#methodName`
- Run the app with Testcontainers-backed services: `TestHotelReservationApplication` (main method in `src/test`)
- Create the first Super Admin (PowerShell): `.\mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--app.seed.super-admin-email=you@example.test --server.port=0"`. Add `--app.seed.super-admin-name=...` to name the account. It queues the invitation and stops; a running app sends the email. Running it again sends a new link while the account is `PENDING`; any other account is refused. Pass the setting on the command line only.

Tests use Testcontainers, so Docker must be running. `TestcontainersConfiguration` starts `postgres:18` and `redis:8.2`.

Local services: `docker compose up -d` in `hotel-reservation/` starts Postgres 18, Redis 8.2, and Mailpit (SMTP on 1025, web UI on 8025). Spring Boot's Docker Compose support also starts these automatically in dev.

Configuration: `application.yaml` reads everything from environment variables. It also imports `.env` in the module directory if present. The `.env*` files contain secrets; do not print or copy them into code or chat. Profiles `staging` and `prod` switch on SMTP auth and STARTTLS.

### Frontend (run from `frontend/`)

- Install: `pnpm install` (the repo pins `pnpm@12.16.1` via `packageManager`)
- Dev server: `pnpm dev` (http://localhost:3000)
- Production build: `pnpm build`
- Lint: `pnpm lint`

- E2E tests: `pnpm test:e2e` (Playwright, `e2e/`). Run by hand. The page specs need no backend; `session.spec.ts` needs the backend on :8081, the test accounts from `guides/02-phase-0-part-3c-guide.md` and `E2E_PASSWORD`.

There is no unit test command yet: the docs mention Vitest, but it is not installed.

Next.js 16 has breaking changes from earlier versions. Before writing frontend code, read the relevant guide in `frontend/node_modules/next/dist/docs/` as `frontend/AGENTS.md` instructs.

## Architecture

### Request path

Browser → Vercel (Next.js, forwards `/api/*`) → NGINX → Spring Boot API → PostgreSQL (Neon in staging/prod), Redis, Stripe, Cloudinary, SMTP. Stripe webhooks go directly to the API through NGINX. The frontend forwards `/api/*` to the backend, adding the real client IP header and a shared secret (`CLIENT_IP_HEADER_NAME`, `CLIENT_IP_SHARED_SECRET`). The same header name must match in the frontend, NGINX, and backend.

### Backend structure

Base package `com.esplenin.hotel_reservation`, organized **by feature** (decided). Each feature package holds its own layers, and shared code sits in top-level folders:

```
auth/ branches/ rooms/ availability/ reservations/ payments/ billing/
notifications/ reports/ audit/ admin/        <- one package per feature, each containing:
    <Feature>Controller, <Feature>Service, <Feature>Repository,
    dto/ (request/response records), mapper/ (MapStruct),
    models/entity/ (JPA entities, composite-key records), models/enums/ (stored enums)
common/models/entity/ common/models/enums/   <- base entity classes, enums used by several features
config/ security/ exceptions/ response/ validation/ utils/   <- shared, no business rules
```

Which package owns which table is listed in `context/architecture.md`. Features depend on each other only through the other feature's service (never its repository or entity), and keep helpers package-private where possible. Repositories sit in `<feature>/repositories/` and are `public` only because of that folder: only their own feature may import them, and `RepositoryAccessTests` fails the build otherwise.

- Entity base classes in `common/models/entity/`: `BaseEntity` (UUIDv7 id) → `CreatedEntity` → `TimestampedEntity` → `VersionedEntity`; pick by the columns the table has. `AssignedIdEntity` is for keys the app sets (composite keys, provider event ids) and implements `Persistable`. `CheckoutIntent` declares its own random UUID.
- Every foreign key is a plain `UUID` field. No `@ManyToOne`/`@OneToMany`, no cascades. Load related rows through the owning feature's service or a query.
- Timestamps come from JPA auditing, which reads the injected `Clock` (`config/TimeConfig`). Tests swap it for `MutableClock`.
- Hibernate runs with `ddl-auto: validate`; an entity that does not match V1 stops startup. `EnumCheckConstraintTests` checks every enum against its CHECK constraint.

- Layering: controller → service → repository. Controllers hold HTTP concerns only, services hold business rules and transactions, repositories hold queries. Authorization (method security plus branch/ownership checks) happens in the service layer, not only the controller.
- Entities map to the Flyway schema; they must not be returned from an API. Use separate request/response DTOs. Map between them with MapStruct.
- Statuses and types are stored as text with CHECK constraints, so map Java enums with `@Enumerated(EnumType.STRING)`, never ordinal or database enums.
- Concurrency-sensitive state (inventory per night, reservation overlap) is guarded in SQL (guarded update, exclusion constraint). Do not replace those with application-level checks.
- Cross-cutting pieces in place: the RFC 7807 exception handler with stable error codes (`exceptions/`), the request-ID filter feeding the logs (`config/RequestIdFilter`), the injected `Clock` (`config/TimeConfig`), a deny-by-default security filter chain with cookie JWT auth and the CSRF cookie (`security/SecurityConfig`), and branch rules for services (`security/CurrentStaff`).
- Dependencies present: JPA, Flyway (Postgres), Redis, Mail, Security, Thymeleaf (email templates), Validation, Web MVC, Lombok, jjwt, MapStruct, springdoc, Bucket4j, Caffeine. Also in `pom.xml`, not used by code yet: Stripe, Cloudinary, Resilience4j, ShedLock, Sentry, AspectJ starter.
- Config properties live under `app.*` in `application.yaml` (`app.jwt`, `app.cookie`, `app.client-ip`, `app.stripe`, `app.cloudinary`, `app.mail`); bind them with `@ConfigurationProperties` rather than scattered `@Value`.
- Tests: `TestcontainersConfiguration` provides Postgres and Redis containers; reuse it for integration tests instead of an in-memory database.

### Access control

Roles: `RECEPTIONIST`, `SUPERVISOR`, `MANAGER`, `SUPER_ADMIN`, plus unauthenticated guests who use private tokens instead of accounts. Authorization must be enforced on the server for every request, with method-level security and ownership checks before any mutation. The frontend's route guard (`proxy.ts`, not `middleware.ts`) is only a convenience. Branch-scoped roles see only their own branch; `SUPER_ADMIN` sees all.

Auth: JWT access tokens (15 min) and rotating refresh tokens (7 days, stored hashed, reuse ends the session family), both in httpOnly cookies. Invitation and reset tokens are single-purpose and stored hashed. CSRF protection is required for state-changing requests.

### Invariants (from `context/architecture.md`)

These must hold in any change, and the docs list the full set:

- A room type is never sold more than its room count. Inventory is claimed per night with a guarded update in date order.
- Two active reservations cannot overlap on the same room (exclusion constraint).
- Reservations and payments are never deleted, only cancelled or voided. The audit log is append-only.
- The server computes prices, taxes, totals, and refunds. Never trust client values.
- Raw card data (number, expiry, CVV) must never reach the server, logs, or the database. Stripe holds card data.
- A card reservation is created only after payment succeeds. Booking details live in a checkout intent until then.
- Stripe webhooks: verify the signature, process each event once, and use idempotency keys on payment calls.
- Money is stored as integer minor units plus a currency code. Dates are branch-timezone dates; timestamps are UTC.
- Taxes and prices are copied onto the reservation at booking time so old bookings do not change.
- Tokens never appear in logs, Sentry, or PostHog.
- Schema changes only through Flyway migrations, forward only. Never edit a migration that has already run. Neon: the app uses the pooled connection, Flyway the direct one.
- Every reservation starts `Pending`; statuses are Pending, Approved, Cancelled, No Show, and the last two are final. A receptionist assigns the room.
- Refunds are all automatic (no cancellation or no-show fees). Only goodwill refunds need approval, within the Supervisor limit, then Manager or Super Admin.
- Guest, invitation, reset and history tokens are stored hashed and single-purpose. Invitation tokens are used up when the password is submitted, not on page load.
- Checkout must not depend on Redis.

### Schema and spec

The authoritative schema is `hotel_schema_v4.1.md` in this folder (39 tables). It supersedes v3.1 and was written to follow spec v0.3, plus the v4.1 review fixes listed at the top of the file. The project documentation v0.4 matches it. If they ever differ on tables or columns, the schema file wins. It must not change until the project owner says so. Behavior comes from the project documentation (S02 scope items, S08 default values). If a requirement is unclear, record it as an open question in `context/progress-tracker.md` instead of guessing.

## Conventions

- Backend API: base path `/api/v1`, JSON only. Lists use `page` and `size` with a maximum size. Payment and booking creation accept an idempotency key. Every response carries a request ID that also appears in logs.
- Errors: one exception handler producing RFC 7807 problem details with stable error codes.
- Use an injected `Clock` for time logic so tests can move time. Use optimistic locking (`@Version`) on records edited concurrently.
- Frontend: TypeScript strict mode, React Hook Form + Zod for forms, TanStack Query for data fetching, next-intl for translations (English, French, Japanese, Chinese). Server components by default.
- Styling uses Tailwind CSS tokens from `context/ui-context.md`. Do not hard-code colors. Do not hand-edit `components/ui/` (generated by the shadcn CLI). Exception approved by the owner (2026-12-02): corner sizes, the `link` and `destructive` colors, and formatting in `button`, `card`, `input` and `label`. After `shadcn add --overwrite`, repeat Step 4 of `guides/01-phase-0-part-3b-guide.md`.
- Do not hard-code limits or durations from the spec; read them from the S08 defaults or branch settings.
- Git: commit format `type(scope): short summary` with types `feat, fix, docs, refactor, test, chore, ci`, imperative mood, 72 characters or less. Branch names use `feature/...`, `fix/...`, `docs/...`, `chore/...`. The `main` branch is protected.

## Working rules

Full rules are in `context/ai-workflow-rules.md`. The ones that matter most day to day:

- Source of truth is `Esplenin_Hotel_Project_Docs_v0.4.docx` (root); the `context/` files summarize it. When sources disagree: numbers and limits come from S08, behavior and permissions from S02 then S03 then S08 rules, pages from S04, technology from S05, tables from the schema file. S02 is the scope contract, so update it before changing scope.
- Start a session by reading `context/progress-tracker.md`. Build order follows S14 phases (Phase 0 Foundation first; core booking flow before cache, rate limiting, NGINX and monitoring).
- A unit is done only when its `Must` cases in `context/test-cases.md` pass, access rules are checked for every role and branch, audit entries and translatable texts exist, and the tracker is updated. Run `./mvnw verify` (backend) and `pnpm build` plus `pnpm lint` (frontend).
- Project skills in `.claude/skills/<name>/SKILL.md` (`/architect`, `/migrate`, `/trace`, `/review`, `/docs-sync`, and others) define the session routine. They run as slash commands.
- One feature per branch; for cross-repo features use the same branch name in both repos and merge the backend first. PRs list the S02 scope numbers they cover.

- Work on one feature unit at a time. Split changes that mix backend and frontend, migrations and business logic, or payments and UI.
- Do not invent product behavior that the spec does not define.
- Do not modify `.env` files, lock files, or `components/ui/*` (except the approved edits listed under Conventions).
- Update `context/progress-tracker.md` and the relevant context file when architecture, conventions, or scope change.
