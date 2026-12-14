# Spec 01 — Search and Price (Phase 1a)

Status: Ratified
Scope items: 1, 2, 3, 4, 5, 17 (branch currency only)
Date: 2026-12-13 (Part 2, inventory service and daily job, added 2026-12-14)

## What we are building

A guest picks a branch, dates, a guest count and a theme. They see every matching room type with live availability and a total calculated by the server, then open a room type for the full price breakdown. The backend gets public read-only endpoints, a nightly inventory job and demo data. The homepage, `/rooms` and `/rooms/[roomTypeId]` switch from sample data to the API.

This is the first of five Phase 1 parts: 1a search and price, 1b booking without a card, 1c card payment, 1d cancel and pay balance, 1e booking history. Each part gets its own spec.

## Language we agreed on

- **Branches, rooms**: public, read-only endpoints over seeded data. The management screens come in Phases 3 and 4.
- **Guests**: the total number of people, checked against `room_types.max_guests`.
- **Price quote**: the price shown during search is informational. It is frozen only on the checkout intent (1b).
- **Booking window**: today + advance days + maximum stay + 7 spare nights.
- **Total rooms** (for a night): active rooms of the type in every building of the branch, minus rooms blocked that night. Cleaning does not lower it.
- **Blocked**: an unreleased `room_blocks` row covers the night. Its end date is not blocked.
- **Today**: the date in the branch timezone, from the injected `Clock`.
- **Correct a night**: recount `total_rooms` for a night that already has a row. `booked_rooms` is never changed by the job.

## Decisions made

- **Demo data**: a separate Flyway seed, loaded in dev and staging only. Production and tests never load it. Reason: legal versions can never be deleted and a branch with reservations cannot be removed, so demo rows in production would be permanent.
- **Guest count**: one number, as in S02 and S04. Every guest counts as an adult (`adults = guests`, `children = 0`), because the docs define no child age. The cost: a tax with `exempt_children` still counts children in online bookings. The demo tax for Kyoto sets `exempt_children` to false.
- **Data loading**: the Next.js server calls the backend directly (`BACKEND_API_URL`) for public, read-only data, with no caching yet. Anything that changes data, polls or uses cookies stays on `/api/*`. Reason: prices arrive with the page, and the guest pages are already server components.
- **Sold-out types**: the search returns them with `roomsLeft` 0, and the page greys them out (S04). TC-003-01 was reworded to match.
- **Legal documents**: moved to 1b, where guests accept them.
- **Reviews**: Scope 18 is built in Phase 5. Until then no review data is returned or shown.

Part 2, inventory service and daily job (2026-12-14):

- **More bookings than rooms**: the job lowers `total_rooms` to `booked_rooms` and logs an error. Reason: keeping the old value, as first written in AC-14, would leave rooms on sale that do not exist. The night now shows as sold out.
- **Who counts rooms**: the `rooms` package counts them and `availability` calls its service, because other packages reach a table only through its owner's service. The single SQL statement in schema section 7 is therefore split in two.
- **Lock first, then count**: the job locks the existing nights in date order, then counts rooms in a new statement. Otherwise it could undo a room block saved at the same moment.
- **One transaction per branch**: if one branch fails, the error is logged and the others still run.

## Where every value comes from

| Value the feature needs | Source | Status |
| --- | --- | --- |
| Branch name, currency, timezone, check-in and check-out times | `branches` | Decided |
| Maximum stay, advance days, down payment, pay after checkout | Branch row in `system_settings`, else the global row | Decided |
| Themes | `themes`, selected by `code` (ids differ per database) | Decided |
| Room name, description, size, beds, capacity, nightly price | `room_types` | Decided |
| Amenities | `amenities`, `room_type_amenities` | Decided |
| Photos | `room_images`, pointing to the `/images/...` files in `frontend/public` | Decided |
| Rooms left | Lowest `total_rooms - booked_rooms` over the nights of the stay | Decided |
| "Show rooms left at 3 or fewer" | S04, stored in backend configuration | Decided |
| Total rooms per night | Active rooms minus blocked rooms, set by the inventory job | Decided |
| Extra inventory nights (7) | Schema section 7, stored in backend configuration (`app.availability.extra-inventory-nights`) | Decided |
| Inventory job interval (24 hours) | Schema section 7 ("Daily"), stored in backend configuration (`app.availability.maintenance-interval`) | Decided |
| Booked rooms | 0 on a new row, never changed by the inventory job | Decided |
| Taxes | `tax_rules` that are active, apply to room nights and cover the stay dates | Decided |
| Subtotal, tax lines, total, down payment | Calculated on the server, rounded half up per tax line | Decided |
| "Today" | Injected `Clock` in the branch timezone | Decided |
| Ratings and reviews | None until Phase 5 | Decided |

## Acceptance criteria

- **AC-1**: The branch list returns active branches only. A closed branch is not listed, and its room types return 404.
- **AC-2**: A room type returns its details, amenities, capacity, nightly price with currency, and photos with the cover first. Inactive or unknown ids return 404.
- **AC-3**: A search returns each active type of the branch that sleeps the guest count. `roomsLeft` is 0 if any night is full or has no inventory row.
- **AC-4**: The exact `roomsLeft` is returned only when it is 3 or fewer. Above that, the API says only that rooms are available.
- **AC-5**: Check-out on or before check-in is refused with 400.
- **AC-6**: With default settings, 14 nights is accepted and 15 refused. Check-in 5 days ahead is accepted, and 6 days ahead or in the past is refused. Each refusal has a stable error code, and a branch override changes the limit.
- **AC-7**: "Today" follows the branch timezone: at one instant, Manila and Kyoto can accept different dates.
- **AC-8**: A quote for more guests than the room type sleeps is refused with a stable error code.
- **AC-9**: Choosing a theme filters the results. The search bar starts on Standard.
- **AC-10**: Total = nightly price x nights + added taxes. Included taxes are listed but not added. Tests cover all four calculation methods, included and added, in PHP and JPY.
- **AC-11**: A price or total sent in a request has no effect on the quote.
- **AC-12**: The quote shows a down payment only when the branch offers one, calculated on the total including taxes.
- **AC-13**: The inventory job fills every night from today (branch timezone) to today + advance days + maximum stay + 7. Running it twice changes nothing.
- **AC-14**: The job corrects `total_rooms` after a room is added, retired, blocked or released. If bookings exceed the real count, it sets `total_rooms` to `booked_rooms` and logs an error with the room type, the night and both counts.
- **AC-15**: These endpoints work signed out and for every staff role. They accept only GET, and never return the Supervisor refund limit.
- **AC-16**: The seed loads in dev and staging, is safe to re-run, and does not load in production or tests.
- **AC-17**: The homepage, `/rooms` and `/rooms/[roomTypeId]` show API data. Empty results, sold out, not found and backend down each have their own state.
- **AC-18**: `pnpm build` passes with no backend running.
- **AC-19**: A room block lowers only its own nights: the start date counts, the end date does not, and a released block has no effect.
- **AC-20**: At one instant when Manila and Kyoto are on different dates, each branch's rows start on its own date. A branch override of advance days or maximum stay changes the last night.
- **AC-21**: Closed branches and inactive room types get no new rows. An active type with no rooms gets rows with 0. Past nights and `booked_rooms` never change.
- **AC-22**: A room block or booking saved while the job runs is not lost.
- **AC-23**: The job runs at app start under a ShedLock lock. A failure in one branch does not stop the others.

## Assumptions

- Same-day check-in can be booked until midnight, branch time.
- The inventory job runs at app start, so a fresh database is searchable at once, and then every 24 hours. It has no fixed hour, because the spare nights make the hour unimportant.
- If the app is killed during a run, the lock stays for up to 2 minutes. A restart inside that time skips the first run and waits 24 hours. This matters only on an empty database, and another restart fixes it.
- An oversold night logs an error on every run until staff fix it. There is no in-app alert yet, because notifications are not built.
- Room type lists are paged. Branches, themes and search results are not, because the page shows them all.
- The homepage category cards use the first branch by name. Its review section is hidden until Phase 5.
- The API returns default-language text only. Translations come in Phase 5.
- The booking pages keep sample data until 1b and 1c. The sample ids change to the seeded ids, so "Book" still works.
- The guest page E2E tests need the backend running from this part on.
- No rate limit on these reads yet. The 500 ms search target (S11) is measured in Phase 6.

## Open decisions

None for 1a. The legal text is needed before 1b: see `docs/legal-text-draft.md`. One question for Scope 42, room blocks beyond the booking window, is in `context/progress-tracker.md`.

## How to build it

Branch `feature/3-room-search` in both repos. Merge the backend first.

1. Backend: seed script, switched on for dev and staging and off in tests
2. Backend: branch settings, branch list and themes
3. Backend: room type list and details
4. Backend: inventory service and daily job
5. Backend: price calculator with unit tests, then the search and quote endpoints
6. Backend: open the public GET routes, then test access and error codes
7. Frontend: server-side API helper, then `/rooms`, room details and the homepage
8. Frontend: error states, sample ids and E2E tests

Step 4 in detail (Part 2), backend only, branch `feature/3-inventory-job`:

1. Add the two settings to `application.yaml` and `AppProperties`
2. `rooms`: a small service that returns the room count per active type and night. Keep it separate from `RoomTypeService`, so the later block service can call inventory without a circular dependency
3. `availability`: a repository that locks nights, inserts missing ones and corrects totals
4. `availability`: `InventoryService`, which maintains one branch in one transaction
5. `availability`: the scheduled job, which loops over active branches
6. Tests for AC-13, AC-14 and AC-19 to AC-23, then `./mvnw verify`
