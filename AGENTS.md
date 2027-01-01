# AGENTS.md

Esplenin is a hotel reservation and payment system: guests book online without an account, and staff run the front desk, money and rooms.

This folder holds one product in three git repositories: `hotel-reservation/` (Spring Boot 4, Java 21), `frontend/` (Next.js 16, React 19, pnpm) and this root (specification, specs and reports). `CLAUDE.md` describes the state of the project and its architecture in full. Read it first.

## Commands

| | Backend (`hotel-reservation/`) | Frontend (`frontend/`) |
| --- | --- | --- |
| Install | none, the Maven wrapper loads what it needs | `pnpm install --frozen-lockfile` |
| Run | `./mvnw spring-boot:run` (port 8081) | `pnpm dev` (port 3000) |
| Typecheck | part of the build | `pnpm exec tsc --noEmit` |
| Lint | none | `pnpm lint` |
| Test | `./mvnw verify` (Docker must run) | `pnpm test:e2e` (Playwright, by hand) |
| Build | `./mvnw verify` | `pnpm build` |

On Windows use `mvnw.cmd`. One backend test: `./mvnw test -Dtest=Class#method`.

## Invariants

- A room type is never sold more than its room count. Nights are claimed with a guarded update, in date order.
- Two active reservations never overlap on one room (exclusion constraint).
- Reservations and payments are never deleted. The audit log is append-only.
- The server computes every price, tax, total and refund. Client amounts are only compared, never used.
- Card data never reaches the server, the logs or the database.
- Stripe webhooks are verified and processed once. Payment calls carry idempotency keys and run with no transaction open.
- Money is integer minor units plus a currency code. Dates are branch dates, timestamps are UTC.
- Tokens are stored hashed, have one purpose, and never appear in logs.
- Access is checked on the server in the service layer, for role and for branch.
- The schema changes only through new Flyway migrations. A migration that has run is never edited.

## Where to look

- `context/architecture.md`, `context/code-standards.md`: read both before designing or writing code
- `context/ui-context.md`: read before any screen. `frontend/AGENTS.md`: read before any frontend code
- `context/ai-workflow-rules.md`: protected files and scoping rules
- `context/progress-tracker.md`: status, decisions and open questions
- `context/test-cases.md`: test cases with their IDs
- `docs/specs/`: build specs with numbered criteria. `hotel_schema_v4.1.md`: tables and columns

There is no `docs/scope/`. The scope is S02 of the project documentation, and the status of each part is in the tracker.

## Git

integration: on
branch prefix: feature/
commit: per-milestone

Commit format: `type(scope): short summary`, 72 characters or less. No co-author trailer. Backend merges before frontend, and frontend before root.

## Loop

retry-limit: 3
parallel: 2
builders-at-once: 4
builders: default=builder
speed-budget: none
pentest: none
deploy-staging: none
deploy-production: none
smoke: none
rollback: none

## How to talk to me

Every message and every report, also from subagents to me:

- The answer first, then the reason. Short sentences and everyday words. Explain a technical word the first time.
- Say what it means for me or for users, not what you did inside.
- One thing to do at the end, or "nothing for you to do".
- Never say that something works without what you ran and what it showed. Say what you did not check. "I do not know" is a good answer.
