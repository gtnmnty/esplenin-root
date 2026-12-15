# Spec 01 — Search and Price (Phase 1a)

Status: Ratified
Scope items: 1, 2, 3, 4, 5, 17 (branch currency only)
Date: 2026-12-13 (Part 2, inventory service and daily job, Part 3, search and quote, and Parts 4 and 5, guest pages, added 2026-12-14)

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
- **Search**: one branch, dates, a guest count and an optional theme. It returns every active room type that sleeps the guests, sold-out ones included. It is separate from the catalog (`GET /room-types`), which knows no dates.
- **Quote**: the full price breakdown for one room type and one stay. It saves nothing and holds no room.
- **Total**: nightly price x nights, plus added taxes. Taxes already inside the price are listed but not added.
- **Tax dates** (schema section 7): percentage and per-stay taxes use the rule valid on the check-in date. Per-night taxes use the rule valid on each night.
- **Sample data**: the hard-coded rooms in the frontend. After Part 5 only the booking, manage and history pages use it, until 1b to 1e replace it.
- **Demo data**: the backend's Flyway seed for dev and staging.
- **Sold out**: the API answered, and at least one night has no free room. The card is greyed out but still shown.
- **Empty**: no room type matches the search.
- **Backend down**: the Next.js server got no usable answer: no connection, a timeout, a 5xx or an unexpected response shape. A refused stay (400) or an unknown room (404) is not "down".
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

Part 3, search and quote (2026-12-14):

- **Category choice**: the guest chooses a room category by picking a result card (Scope 4). The search has no category filter (owner, 2026-12-14). Reason: the S04 search bar lists none, and a search filtered to one theme shows at most one room type per category.
- **One search call**: `GET /api/v1/availability` returns the full catalog room type, the availability and the stay total for each result, but no tax lines. Reason: the results page needs one request, and the catalog is paged while the search is not.
- **Sold-out quote**: `GET /api/v1/room-types/{id}/quote` answers 200 with the full price and `available` false. Reason: sold out is a valid answer, and the room page shows the price next to the "sold out" message. 409 is kept for booking in 1b.
- **Error codes**: each refused stay has its own code, all with status 400, because the guest needs a different fix for each. They are checked in this order and only the first problem is returned:

| Code | When | Search | Quote |
| --- | --- | --- | --- |
| `STAY_DATES_INVALID` | Check-out is on or before check-in | Yes | Yes |
| `CHECK_IN_PAST` | Check-in is before today in the branch timezone | Yes | Yes |
| `CHECK_IN_TOO_FAR` | Check-in is later than today + advance days | Yes | Yes |
| `STAY_TOO_LONG` | More nights than the maximum stay | Yes | Yes |
| `TOO_MANY_GUESTS` | More guests than the room type sleeps | No, the type is left out | Yes |

Parts 4 and 5, guest pages (2026-12-14):

- **Split**: Part 4 is the API helper, the search bar and `/rooms`. Part 5 is the room page and the homepage, and it closes Phase 1a. Reason: each part leaves a working site. The sample ids change in Part 4, so "Book" keeps working.
- **Sold-out demo room**: the demo seed gets a Kyoto "Luxueux" with no rooms. Reason: the demo data has no reservations or blocks, so no room type was ever sold out, and the E2E tests cannot fake an answer that the Next.js server fetches. A seeded room block would need an employee as its creator.
- **All themes**: the theme dropdown gets "All themes" (`theme=all` in the URL; the API is then called without a theme). Standard stays the default on the homepage and on plain `/rooms`, as Scope 4 says. A missing or unknown theme counts as Standard. Every result card shows its theme name, because one search can now list two rooms of the same category.
- **Guest limit**: the guest dropdown stops at the highest `maxGuests` of the chosen branch, worked out from the room type list. The list is read in pages of 100 until all room types are loaded. Reason: no endpoint returns the number, and `branches` cannot ask `rooms` for it without a circular dependency. If the list grows large, a small endpoint in `rooms` can replace it.
- **Backend down**: the homepage keeps its fixed content, shows one message in place of the search bar and hides both room carousels. `/rooms` and the room page show one error state with "Try again". Reason: a short backend restart must not take down the front page.

## Where every value comes from

| Value the feature needs | Source | Status |
| --- | --- | --- |
| Branch name, currency, timezone, check-in and check-out times | `branches` | Decided |
| Maximum stay, advance days, down payment, pay after checkout | Branch row in `system_settings`, else the global row | Decided |
| Themes | `themes`, selected by `code` (ids differ per database) | Decided |
| Room name, description, size, beds, capacity, nightly price | `room_types` | Decided |
| Amenities | `amenities`, `room_type_amenities` | Decided |
| Photos | `room_images`, pointing to the `/images/...` files in `frontend/public` | Decided |
| `available`, `roomsLeft` | Lowest `total_rooms - booked_rooms` over the nights of the stay; 0 if a night has no row | Decided |
| "Show rooms left at 3 or fewer" | S04, stored in backend configuration (`app.availability.few-rooms-left`) | Decided |
| Total rooms per night | Active rooms minus blocked rooms, set by the inventory job | Decided |
| Extra inventory nights (7) | Schema section 7, stored in backend configuration (`app.availability.extra-inventory-nights`) | Decided |
| Inventory job interval (24 hours) | Schema section 7 ("Daily"), stored in backend configuration (`app.availability.maintenance-interval`) | Decided |
| Booked rooms | 0 on a new row, never changed by the inventory job | Decided |
| Taxes | `tax_rules` of the branch that are active, apply to room nights (`ROOM` or `ALL`) and are valid on the dates given under "Tax dates" | Decided |
| Persons for per-person taxes | The guest count | Decided |
| Subtotal, tax lines, total, down payment | Calculated on the server, rounded half up per tax line | Decided |
| "Today" | Injected `Clock` in the branch timezone | Decided |
| Ratings and reviews | None until Phase 5 | Decided |
| Themes in the dropdown | `GET /themes`, plus "All themes" from the translations | Decided |
| Guest limit in the dropdown | Highest `maxGuests` per branch, from `GET /room-types` | Decided |
| Rooms on `/rooms` without dates | `GET /room-types` | Decided |
| Rooms, rooms left and stay total on `/rooms` with dates | `GET /availability` | Decided |
| Nightly price, tax lines and total on the room page | `GET /room-types/{id}/quote` | Decided |
| "Today" in the date picker | Browser clock in the branch timezone; the API has the final say | Decided |
| How long the Next.js server waits for the backend (5 seconds) | Constant in the frontend API helper; no document gives a number | Assumption |

## Acceptance criteria

- **AC-1**: The branch list returns active branches only. A closed branch is not listed, and its room types return 404.
- **AC-2**: A room type returns its details, amenities, capacity, nightly price with currency, and photos with the cover first. Inactive or unknown ids return 404.
- **AC-3**: A search returns each active type of the branch that sleeps the guest count. If any night is full or has no inventory row, `available` is false and `roomsLeft` is 0.
- **AC-4**: `roomsLeft` holds the exact number only when it is 3 or fewer. Above that it is null and `available` is true.
- **AC-5**: Check-out on or before check-in is refused with 400.
- **AC-6**: With default settings, 14 nights is accepted and 15 refused. Check-in 5 days ahead is accepted, and 6 days ahead or in the past is refused. Each refusal has a stable error code, and a branch override changes the limit.
- **AC-7**: "Today" follows the branch timezone: at one instant, Manila and Kyoto can accept different dates.
- **AC-8**: A quote for more guests than the room type sleeps is refused with 400 `TOO_MANY_GUESTS`. The search leaves that type out.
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
- **AC-24**: For the same room type, stay and guests, the search and the quote return the same total and availability.
- **AC-25**: A quote for a sold-out type returns 200 with the full price, `available` false and `roomsLeft` 0.
- **AC-26**: Each refused stay returns 400 with its own code from the Part 3 list. If several apply, the first in that order is returned. A missing or badly written date returns `BAD_REQUEST`, and a guest count below 1 returns `VALIDATION_FAILED`.
- **AC-27**: If a per-night tax changes mid-stay, the quote has one line per rule, each charged for its own nights. A rule's last date is included. A percentage or per-stay tax follows the check-in date only.
- **AC-28**: Switched-off rules, `EXTRAS` rules and other branches' rules never affect a price. Tax lines follow `sort_order`.
- **AC-29**: A search in an unknown or closed branch returns 404. So does a quote for an unknown or inactive type, or one in a closed branch.

Part 4, search bar and `/rooms`:

- **AC-30**: After the seed runs, Kyoto "Luxueux" is returned with `available` false and `roomsLeft` 0 for any valid stay. Running the seed again adds nothing.
- **AC-31**: The branch dropdown lists exactly the active branches from the API. The theme dropdown lists "All themes" and the active themes, and starts on Standard.
- **AC-32**: The guest dropdown stops at the largest room of the chosen branch. With the demo data: 4 in Manila, 3 in Kyoto.
- **AC-33**: `/rooms` without dates lists the matching room types with nightly prices, no total and no Book button. A missing or unknown theme lists Standard only; `theme=all` lists every theme.
- **AC-34**: A valid search shows the API's total in the branch currency, with no conversion. "Rooms left: N" shows only when the API sends 1 to 3. Sold-out cards come last, are greyed out and cannot be booked.
- **AC-35**: A stay the API refuses shows the message for its own error code, with that branch's limits, above the undated list.
- **AC-36**: A search that matches nothing shows the empty state with "Clear search".
- **AC-37**: With the backend down, `/rooms` shows the error state with a working "Try again". The header and footer stay.
- **AC-38**: "View details" and "Book" open the same room and stay on the next page.
- **AC-39**: A room with no photo, size, bed or description still shows. An unknown amenity gets a general icon.

Part 5, room page and homepage:

- **AC-40**: The room page shows API data. An unknown, inactive or badly written id returns a real 404. With the backend down it shows the error state, never "not found".
- **AC-41**: The price box shows the quote's nightly price, each tax line and total unchanged. Included taxes are listed but not added. Two tax lines with the same name both show.
- **AC-42**: Sold out shows the price and a disabled Book button. Too many guests, a refused stay and a search for another branch each show their own message and no Book button.
- **AC-43**: The homepage carousels show API rooms with prices in each branch's currency.
- **AC-44**: With the backend down, the homepage answers 200 with its fixed content, one search message with "Try again", and no carousels.
- **AC-45**: The homepage and the room page show no ratings or reviews, and the homepage menu has no "Reviews" link.
- **AC-46**: `/`, `/rooms` and the room page import no sample data, send no cookies to the backend, and look the same signed out and for every staff role.

## Assumptions

- Same-day check-in can be booked until midnight, branch time.
- The inventory job runs at app start, so a fresh database is searchable at once, and then every 24 hours. It has no fixed hour, because the spare nights make the hour unimportant.
- If the app is killed during a run, the lock stays for up to 2 minutes. A restart inside that time skips the first run and waits 24 hours. This matters only on an empty database, and another restart fixes it.
- An oversold night logs an error on every run until staff fix it. There is no in-app alert yet, because notifications are not built.
- Room type lists are paged. Branches, themes and search results are not, because the page shows them all.
- `guests` is required on the search and the quote, because it can change the price.
- Without a theme, the search returns all themes. An unknown theme returns an empty list, like the catalog.
- Search results are sorted by name. The page moves sold-out types to the end.
- `downPaymentMinor` is null when the branch offers no down payment. Pay after checkout is read from the branch settings.
- The price calculator takes one guest number. Children are added when staff bookings are built.
- Rooms in closed buildings and room types of inactive themes still appear. Both are open questions in `context/progress-tracker.md`.
- The homepage category cards use the first branch by name. With the demo data this is Kyoto (4 cards), not Manila (5 cards) as in the sample data. Its review section is hidden until Phase 5.
- The `/rooms` URL uses the branch code (`branch=MNL`), not its id: it is readable, unique and the same in every database. Room pages use the room type id.
- The room page shows the down payment as a percentage (S04). The amount appears on `/book`.
- API responses are checked with Zod. Failures are logged on the Next.js server.
- The API returns default-language text only. Translations come in Phase 5.
- The booking pages keep sample data until 1b and 1c. The sample ids change to the seeded ids, so "Book" still works. Their local price preview could differ from the API if the demo taxes change.
- The guest page E2E tests need the backend running from Part 4 on. CI does not run them. "Backend down" is checked by hand.
- No rate limit on these reads yet. The 500 ms search target (S11) is measured in Phase 6.

## Open decisions

None for 1a. The legal text is needed before 1b: see `docs/legal-text-draft.md`. One question for Scope 42, room blocks beyond the booking window, is in `context/progress-tracker.md`.

## How to build it

Merge the backend first. The branch of each part is named in its steps below.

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

Steps 5 and 6 in detail (Part 3), backend only, branch `feature/3-search-and-quote` from an updated `main`. Steps 7 and 8 are Parts 4 and 5:

1. `branches`: a tax rule repository, and a service that returns a branch's active room taxes for a stay
2. `availability`: the price calculator, with unit tests for AC-10, AC-12, AC-27 and AC-28 in PHP and JPY
3. `availability`: the stay checks and the five error codes
4. `rooms`: an unpaged list of the types that fit a branch, theme and guest count
5. `availability`: the rooms-left query, then the search and quote services and controller
6. Open `GET /api/v1/availability` and `GET /api/v1/room-types/*/quote` in `SecurityConfig`
7. Integration tests for the remaining criteria, test case rows, then `./mvnw verify`

Steps 7 and 8 in detail (Part 4, search bar and `/rooms`), branch `feature/3-guest-rooms` in both repos:

1. Backend: add the Kyoto room with no rooms to the demo seed, update the counts in `DemoSeedTests`, then `./mvnw verify`
2. Frontend: a server-side API helper with Zod schemas, the 5 second limit and the "backend down" error
3. Frontend: change the sample data to the seeded ids and codes, add the Kyoto room, and match its room counts to the seed
4. Frontend: the search bar takes branches, themes and guest limits as props, on `/rooms` and the homepage, with the homepage's "backend down" message
5. Frontend: `/rooms` with the list, the search, refused stays, and the empty and error states
6. E2E tests for AC-31 to AC-36 and AC-38, then `pnpm lint` and `pnpm build`

Steps 7 and 8 in detail (Part 5, room page and homepage), frontend only, branch `feature/3-room-page` from an updated `main`:

1. Room page: details, quote and its states. Remove `generateStaticParams`, so the build needs no backend
2. `PriceBreakdown`: key the rows by position, because two tax lines can have the same name
3. Homepage: carousels from the API; remove the reviews section and its menu link
4. E2E tests for AC-40 to AC-43 and AC-45. By hand, with the backend stopped: AC-18, AC-37 and AC-44
5. Update TC-001-01, TC-002-01, TC-004-01 and TC-017-02 in `context/test-cases.md`, and the tracker
