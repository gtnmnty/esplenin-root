# Test Cases

Project: Esplenin Hotel Reservation and Payment System (docs v0.4)

Update the Status column after every test run. The test suite and CI are the source of truth for results. This file is the checklist.

## How to Use

- Every case has an ID: `TC-[scope number]-[two digits]`, for example `TC-014-01`. The scope number is from S02 "Each role can do"
- Cases from the S02 "Each role cannot do" list use `TC-X[cannot number]-01`, for example `TC-X25-01`
- Put the ID at the start of the real test name, so a case can be matched to its test
- `/test` updates Status after each run
- A `Must` case that is `FAILING` or `NOT WRITTEN` blocks a release

## Status Key

| Status | Meaning |
| --- | --- |
| `NOT WRITTEN` | Case is listed, test does not exist yet |
| `PASSING` | Automated test exists and passed on the last run |
| `FAILING` | Automated test exists and failed on the last run |
| `MANUAL-PENDING` | Must be checked by hand, not done yet |
| `MANUAL-PASSED` | Checked by hand and worked |
| `SKIPPED` | Intentionally not run, reason in Notes |

## Priority Key

| Priority | Meaning |
| --- | --- |
| `Must` | Release is blocked if it fails or is missing |
| `Should` | Fix soon, does not block |
| `Could` | Nice to have |

## Type Key

`Unit` (JUnit 5, Mockito, Vitest), `Integration` (Testcontainers with real PostgreSQL, Flyway), `E2E` (Playwright), `Concurrency` (parallel requests), `Manual`

## Defaults Used In These Cases (from S08)

Max stay 14 nights. Max advance booking 5 days. Down payment at least 30%. Receptionist date changes 2 per reservation. Email code 6 digits, 10 minutes, 5 wrong guesses per code, 3 code requests per 15 minutes. 2 active unpaid reservations per email. Sign-in lock after 5 failures in 15 minutes for 30 minutes. Invitation link 48 hours. Reset link 10 minutes. Manage link until 30 days after checkout. If a number changes in S08, change it here too.

## Guest: Search and Price

Scope items: 1, 2, 3, 4, 5, 17

| ID | Scope | Case | Type | Priority | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TC-001-01 | 1 | Room types page shows photos, amenities, capacity and price per night | Integration | Should | PASSING | `RoomCatalogTests` (API), `guest-pages.spec.ts` (/rooms, Spec 01 Part 4). `guest-pages.spec.ts` also covers the room page (TC-001-07). Spec 01 Part 5 moved the room page and the homepage to the API |
| TC-002-01 | 2 | Branch dropdown lists active branches only; a closed branch is not selectable | Integration | Should | NOT WRITTEN | API leaves closed branches out (`RoomCatalogTests`) and the dropdown lists the API branches (TC-002-03). No test closes a branch and checks the dropdown |
| TC-003-01 | 3 | Search offers only room types that are free on every night for the dates and guest count; a sold-out type is returned with 0 rooms left | Integration | Must | PASSING | `AvailabilityTests` (Spec 01 AC-3) |
| TC-003-02 | 3 | Check-out on or before check-in is rejected | Integration | Must | PASSING | `AvailabilityTests` (AC-5) |
| TC-003-03 | 3 | A stay of 14 nights is accepted and 15 nights is refused | Integration | Must | PASSING | `AvailabilityTests` (AC-6); max stay default |
| TC-003-04 | 3 | Check-in 5 days ahead is accepted and 6 days ahead is refused | Integration | Must | PASSING | `AvailabilityTests` (AC-6); also covers the past and a branch override |
| TC-003-05 | 3 | Guest count above the room type capacity is refused | Integration | Should | PASSING | `AvailabilityTests` (AC-8): refused in a quote, left out of search |
| TC-004-01 | 4 | Theme is Standard by default; choosing another theme filters the results | Integration | Should | PASSING | `RoomCatalogTests`, `AvailabilityTests` (API); `guest-pages.spec.ts` (Standard default, one theme, All themes, unknown theme) |
| TC-005-01 | 5 | Price breakdown equals nightly rate x nights plus taxes, matching the server calculation exactly | Unit | Must | PASSING | `PriceCalculatorTests` (AC-10) |
| TC-005-02 | 5 | Percentage and fixed taxes, included and added, give the correct total | Unit | Must | PASSING | `PriceCalculatorTests` (AC-10): all four methods in PHP and JPY |
| TC-005-03 | 5 | A price or total sent by the browser is ignored; the server recalculates | Integration | Must | PASSING | `AvailabilityTests` (AC-11) |
| TC-005-04 | 5 | 'Today' and all cutoffs use the branch timezone, not the server timezone | Integration | Must | PASSING | `AvailabilityTests` (AC-7): search and quote; later cutoffs get their own cases |
| TC-017-01 | 17 | Language switch changes all visible text in English, French, Japanese and Chinese | E2E | Should | NOT WRITTEN |  |
| TC-017-02 | 17 | Prices show in the branch currency with no conversion | Integration | Must | PASSING | `RoomCatalogTests`, `AvailabilityTests` (API); `guest-pages.spec.ts` (/rooms in PHP and JPY); the room page and the homepage carousels in TC-005-09, TC-003-26 and TC-017-03 |
| TC-001-02 | 1 | An inactive or unknown room type, or one of a closed branch, returns 404 and is left out of search | Integration | Must | PASSING | `RoomCatalogTests` |
| TC-001-03 | 1 | The public catalog can be read signed out and by every staff role, and accepts no writes | Integration | Must | PASSING | `RoomCatalogTests` |
| TC-001-04 | 1 | The room type list is paged within limits, in a stable order; bad values are refused with 400 | Integration | Should | PASSING | `RoomCatalogTests` |
| TC-001-05 | 1 | Demo data loads in dev and staging only and is safe to run again | Integration | Must | PASSING | `DemoSeedTests`, `RoomCatalogTests`; the built Docker image was not run |
| TC-002-02 | 2 | A branch setting overrides the global one; the Supervisor refund limit is never returned | Integration | Must | PASSING | `RoomCatalogTests` |
| TC-003-06 | 3 | The inventory job gives every active room type one row for each night from today to today + advance days + maximum stay + 7; a second run changes nothing | Integration | Must | PASSING | `InventoryTests` (Spec 01 AC-13) |
| TC-003-07 | 3 | The job recounts total rooms after a room is added, retired, blocked or released; a block covers its start date but not its end date; a room in a closed building is not counted | Integration | Must | PASSING | `InventoryTests` (AC-14, AC-19; Spec 06 AC-41) |
| TC-003-08 | 3 | A night with more bookings than rooms is set to the booked count and logged as an error | Integration | Must | PASSING | `InventoryTests` (AC-14) |
| TC-003-09 | 3 | Each branch's window starts on its own date and follows its own advance and stay settings | Integration | Must | PASSING | `InventoryTests` (AC-20) |
| TC-003-10 | 3 | Closed branches and inactive room types get no new rows, a type with no rooms gets 0, and past nights are left as they were | Integration | Should | PASSING | `InventoryTests` (AC-21) |
| TC-003-11 | 3 | A booking or room block saved while the job runs is not lost | Concurrency | Must | PASSING | `InventoryTests` (AC-22) |
| TC-003-12 | 3 | The job runs at app start under a lock, and a failure in one branch does not stop the others | Integration | Should | PASSING | `InventoryJobTests`, `InventoryJobFailureTests` (AC-23) |
| TC-003-13 | 3 | The exact number of rooms left is returned only at 3 or fewer; above that the API says only that rooms are available | Integration | Must | PASSING | `AvailabilityTests` (AC-4) |
| TC-003-14 | 3 | Each refused stay has its own error code and only the first problem is returned; missing or badly written input is refused with 400 | Integration | Must | PASSING | `AvailabilityTests` (AC-26) |
| TC-003-15 | 3 | A search in an unknown or closed branch, and a quote for an unknown, inactive or closed-branch room type, return 404 | Integration | Must | PASSING | `AvailabilityTests` (AC-29) |
| TC-003-16 | 3 | A sold-out quote returns 200 with the full price and not available; search and quote agree on the total | Integration | Must | PASSING | `AvailabilityTests` (AC-24, AC-25) |
| TC-003-17 | 3 | Search and quote can be read signed out and by every staff role, accept no writes and never return the Supervisor refund limit | Integration | Must | PASSING | `AvailabilityTests` (AC-15) |
| TC-005-05 | 5 | A nightly tax that changes mid-stay is charged per rule for its own nights; percentage and per-stay taxes follow the check-in date | Unit | Must | PASSING | `PriceCalculatorTests`, `AvailabilityTests` (AC-27) |
| TC-005-06 | 5 | A down payment is quoted only when the branch offers one, as a share of the total with taxes | Integration | Must | PASSING | `AvailabilityTests`, `PriceCalculatorTests` (AC-12) |
| TC-005-07 | 5 | Switched-off, expired, extras-only and other branches' taxes never affect a price; tax lines keep their order | Integration | Must | PASSING | `AvailabilityTests` (AC-28) |
| TC-005-08 | 5 | Each tax is calculated on the room subtotal only, never on top of another tax | Unit | Must | PASSING | `PriceCalculatorTests` |
| TC-001-06 | 1 | The Kyoto "Luxueux" demo room type has no rooms, so it is returned sold out for any valid stay; running the seed again adds nothing | Integration | Must | PASSING | `DemoSeedTests` (Spec 01 AC-30) |
| TC-002-03 | 2 | The branch dropdown lists the active branches from the API | E2E | Should | PASSING | `guest-pages.spec.ts` (AC-31). Other active branches may exist locally |
| TC-003-18 | 3 | /rooms without dates lists the room types with nightly prices, no total and no Book button | E2E | Should | PASSING | `guest-pages.spec.ts` (AC-33) |
| TC-003-19 | 3 | A stay the API refuses shows the message for its own error code with the branch limits, above the undated list | E2E | Must | PASSING | `guest-pages.spec.ts` (AC-35): past, wrong order, too far, too long |
| TC-003-20 | 3 | A valid search shows the API total in the branch currency, "Rooms left" only at 1 to 3, and sold-out types last, greyed out and not bookable | E2E | Must | PASSING | `guest-pages.spec.ts` (AC-34) |
| TC-003-21 | 3 | The guest dropdown stops at the largest room of the chosen branch | E2E | Should | PASSING | `guest-pages.spec.ts` (AC-32): 4 in Manila, 3 in Kyoto |
| TC-003-22 | 3 | A search that matches nothing shows the empty state with "Clear search" | E2E | Should | PASSING | `guest-pages.spec.ts` (AC-36) |
| TC-003-23 | 3 | With the backend down, /rooms shows the error state with a working "Try again", and the homepage shows its search message | Manual | Should | MANUAL-PENDING | Spec 01 AC-37 and AC-44: needs the backend stopped, so CI does not run it. Checked by Claude in the browser on 2026-12-15; the developer has not confirmed |
| TC-003-24 | 3 | "View details" and "Book" on a result open the same room with the same stay | E2E | Should | PASSING | `guest-pages.spec.ts` (AC-38) |
| TC-003-25 | 3 | A room with no photo, size, bed or description still shows, and an unknown amenity gets a general icon | Unit | Should | NOT WRITTEN | Spec 01 AC-39. Vitest is not installed and no demo room lacks these values |
| TC-004-02 | 4 | "Back to Rooms" from a room page keeps the guest's theme choice | E2E | Should | PASSING | `guest-pages.spec.ts`; found by the Part 4 review |
| TC-004-03 | 4 | Rooms of a theme that is switched off are hidden from search, lists, details and quotes and cannot be booked; existing bookings keep their names | Integration | Must | PASSING | Spec 08 AC-12, AC-13. ThemeSwitchedOffTests; also tried by hand |
| TC-001-07 | 1 | The room page shows the API room: name, theme, branch, facts, amenities, photos and nightly price | E2E | Must | PASSING | `guest-pages.spec.ts` (Spec 01 AC-40) |
| TC-001-08 | 1 | An unknown, inactive or badly written room id returns a real 404 | E2E | Must | PASSING | `guest-pages.spec.ts` (AC-40) |
| TC-001-09 | 1 | The homepage and the room page show no ratings or reviews, and the homepage menu has no "Reviews" link | E2E | Should | PASSING | `guest-pages.spec.ts` (AC-45). Reviews come in Phase 5 |
| TC-003-26 | 3 | A sold-out room page shows the full price and a disabled Book button | E2E | Must | PASSING | `guest-pages.spec.ts` (AC-42) |
| TC-003-27 | 3 | Too many guests, a refused stay and a search for another branch each show their own message on the room page and no Book button | E2E | Must | PASSING | `guest-pages.spec.ts` (AC-42) |
| TC-003-28 | 3 | With the backend down, the room page shows the error state and never "not found", and the homepage keeps its fixed content with one search message and no carousels | Manual | Should | MANUAL-PENDING | Spec 01 AC-40 and AC-44: needs the backend stopped, so CI does not run it |
| TC-005-09 | 5 | The room page price box shows the quote's nightly price, each added tax line and the total unchanged; included taxes are listed, not added | E2E | Must | PASSING | `guest-pages.spec.ts` (AC-41) |
| TC-005-10 | 5 | Two tax lines with the same name both show in the price breakdown | Unit | Should | NOT WRITTEN | Spec 01 AC-41. Vitest is not installed and no demo branch has two taxes with one name |
| TC-005-11 | 5 | The booking pages show the server's total and down payment for the stay, from the same quote as the room page | E2E | Must | PASSING | `booking-pages.spec.ts` (Spec 01 AC-41, audit M-1). With the backend stopped both pages show the "This page could not load" state (checked by hand). The amount due on `/book/payment` comes from start payment (TC-008-19) |
| TC-017-03 | 17 | The homepage carousels show API rooms with prices in each branch's currency | E2E | Must | PASSING | `guest-pages.spec.ts` (AC-43). The fan keeps its other slides hidden, so the test checks they are in the page |
| TC-017-04 | 17 | `/`, `/rooms` and the room page import no sample data, send no cookies to the backend and look the same signed out and for every staff role | Manual | Should | MANUAL-PENDING | Spec 01 AC-46: a code check, no test can see the import graph |

## Guest: Booking and Payment

Scope items: 6, 7, 8, 9, 15, 22

| ID | Scope | Case | Type | Priority | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TC-006-01 | 6 | Valid main guest details (name, email, phone, country) create a checkout intent | Integration | Must | PASSING | Spec 02 AC-6. CheckoutIntentTests |
| TC-006-02 | 6 | Missing or invalid name, email, phone or country is rejected with a clear error | Unit | Must | PASSING | Spec 02 AC-8. CheckoutIntentTests (field matrix and the 150 and 254 limits); the test is Integration |
| TC-006-03 | 6 | /book, code request and history-link request return 429 when the rate limit is exceeded | Integration | Should | PASSING | The /book and code request parts: Spec 02 AC-16, AC-18 (CheckoutIntentTests tc006_03_*, tc009_08_*). The history-link part: Spec 05 AC-6, 3 requests per email and 5 per IP in 15 minutes, with or without bookings (BookingHistoryLinkTests) |
| TC-006-04 | 6 | The checkout intent freezes the server's price: one night row per date, tax lines with their rule ids, subtotal, tax and total equal to the public quote; a price or total sent in the request has no effect | Integration | Must | PASSING | Spec 02 AC-6, AC-7. CheckoutIntentTests, AvailabilityTests |
| TC-006-05 | 6 | Creating an intent refuses a stay with the Spec 01 codes in their order; an unknown or inactive room type or a closed branch is 404; a full night is 409 ROOM_UNAVAILABLE, and a full check-out night does not count | Integration | Must | PASSING | Spec 02 AC-9. CheckoutIntentTests, AvailabilityTests |
| TC-006-06 | 6 | Creating an intent returns only the first problem, in the order input, stay rules, availability, payment option, outstanding balance, unpaid limit, legal versions | Integration | Must | PASSING | Spec 02 AC-14. CheckoutIntentTests |
| TC-006-07 | 6 | The same Idempotency-Key and email return the first intent and send no second code, also when sent at the same moment; the same key with another email is 409 IDEMPOTENCY_KEY_REUSED | Concurrency | Must | PASSING | Spec 02 AC-15. CheckoutIntentTests, CheckoutIntentConcurrencyTests |
| TC-006-08 | 6 | Creating an intent needs an Idempotency-Key that is a UUID (else 400) and the CSRF token | Integration | Must | PASSING | Spec 02 AC-40 (part). CheckoutIntentTests |
| TC-006-09 | 6 | A new code for an intent 24 hours old or older is 410 CHECKOUT_EXPIRED (one second before still works), an unknown intent is 404, and a completed intent gets 204 with nothing sent | Integration | Must | PASSING | Spec 02 AC-19. CheckoutIntentTests with MutableClock. Verify gets the same 410 in Part 3 |
| TC-006-10 | 6 | A create refused by the IP limit does not use up one of the email's tries: after the IP is full, the same email still creates from another IP | Integration | Should | PASSING | Audit 10 L-3 (IP checked first). CheckoutIntentTests |
| TC-006-11 | 6 | The reservation carries the price frozen on the intent, nights and tax lines included, even when the room price or a tax rate changed after step 1 | Integration | Must | PASSING | Spec 02 AC-22. CheckoutVerifyTests |
| TC-006-12 | 6 | At verify, a check-in now in the past, an inactive room type, a closed branch, pay after checkout turned off, an outstanding balance or a reached unpaid limit each refuse with their own code; nothing is booked, no night is claimed and the same code still works once the rule passes | Integration | Must | PASSING | Spec 02 AC-25. CheckoutVerifyTests with MutableClock |
| TC-006-13 | 6 | A night that filled up after step 1 refuses the verify with 409 ROOM_UNAVAILABLE and no night of the stay stays claimed | Integration | Must | PASSING | Spec 02 AC-26. CheckoutVerifyTests |
| TC-006-14 | 6 | Many guests verifying for the last room of a type at once make exactly one reservation; `booked_rooms` never passes `total_rooms` | Concurrency | Must | PASSING | Spec 02 AC-27, 6 threads. CheckoutVerifyTests. The card version with 50 guests and refunds is TC-008-09 (1c) |
| TC-006-15 | 6 | The reservation number is `<branch code>-<booking date yyMMdd, branch time>-<4 characters without 0 O 1 I L>`; a clash with an existing number is retried and both bookings succeed | Integration | Must | PASSING | Spec 02 AC-30. CheckoutVerifyTests (a spy forces the clash: 4 clashes still book, the fifth gives up with nothing booked and the code live; a UTC date that differs from Manila's) |
| TC-006-16 | 6 | Verify on a completed intent answers 204 and books nothing more, also when the same code is sent several times at once | Concurrency | Must | PASSING | Spec 02 AC-31. CheckoutVerifyTests |
| TC-006-17 | 6 | The checkout status returns only OPEN or COMPLETED; an unknown, expired or deleted intent is 404; verify on an expired intent is 410 and on an unknown one 404; no response of verify or status holds guest or booking data | Integration | Must | PASSING | Spec 02 AC-19 (verify part: books one second before 24 hours, 410 at 24 hours; an intent that expires during a number clash retry is 410 with nothing booked and the code live), AC-32. CheckoutVerifyTests with MutableClock |
| TC-006-18 | 6 | The first claim on a completed intent returns a manage token and sets `claimed_at`; a second claim is 409 LINK_ALREADY_CLAIMED, a claim on an open intent 409 CHECKOUT_NOT_COMPLETED, an unknown intent 404; four claims at once give one token | Concurrency | Must | PASSING | Spec 02 AC-33. CheckoutVerifyTests; an open intent past its life is 404 and stays unclaimed |
| TC-006-19 | 6 | Verify and the manage link claim need the CSRF token; a code that is not digits is 400 VALIDATION_FAILED and books nothing | Integration | Should | PASSING | Spec 02 AC-40 (part). CheckoutVerifyTests |
| TC-006-20 | 6 | Every 1b endpoint (legal documents, create, new code, verify, status, manage link, manage booking) answers the same signed out and signed in as each of the four staff roles; each of the four POSTs is refused with CSRF_INVALID without the CSRF token | Integration | Must | PASSING | Spec 02 AC-40. ManageBookingTests, with real access cookies. The cancel call of 1d is in the same test. The balance payment call is not: its CSRF check is in BalancePaymentTests, but no test compares the staff roles on it |
| TC-006-21 | 6 | Pay in full, Down payment and Pay after checkout show their amounts and can be chosen; pay in full is chosen first; the button says "Continue to Payment" for a card and "Confirm booking" otherwise | E2E | Must | PASSING | Spec 03 AC-44, AC-45 (replaces Spec 02 AC-52). `booking-pages.spec.ts` |
| TC-006-22 | 6 | A branch with full payment only offers that one option | E2E | Must | PASSING | Spec 03 AC-44 (replaces Spec 02 AC-52). `booking-pages.spec.ts` |
| TC-006-23 | 6 | A missing or wrong field shows its error and sends no request; a phone needs + and 7 to 15 digits | E2E | Must | PASSING | Spec 02 AC-53. `booking-pages.spec.ts` |
| TC-006-24 | 6 | The create request carries the guest, the stay, `PAY_AFTER_CHECKOUT`, the three current version ids and the marketing flag, and no price | E2E | Must | PASSING | Spec 02 AC-44, AC-53. `booking-pages.spec.ts` |
| TC-006-25 | 6 | An unchanged repeat keeps the `Idempotency-Key`; a changed value, a refused verify or "Start again" makes a new one | E2E | Must | PASSING | Spec 02 AC-54. `booking-pages.spec.ts` |
| TC-006-26 | 6 | The button is off while the request runs, and a double submit sends one request | E2E | Must | PASSING | Spec 02 AC-54. `booking-pages.spec.ts` |
| TC-006-27 | 6 | Each refusal of the create request shows its own message and effect and keeps the form filled (11 codes) | E2E | Must | PASSING | Spec 02 AC-55. `booking-pages.spec.ts` |
| TC-006-28 | 6 | A rule refusal at verify closes the dialog and gives the same message and effect (10 codes) | E2E | Must | PASSING | Spec 02 AC-56. `booking-pages.spec.ts` |
| TC-006-29 | 6 | The block for an unpaid balance or the unpaid limit lifts when the email changes and returns with that email | E2E | Must | PASSING | Spec 02 AC-55. `booking-pages.spec.ts` |
| TC-006-30 | 6 | A 429 shows the wait from `Retry-After`; any other failure shows a general message | E2E | Must | PASSING | Spec 02 AC-55. `booking-pages.spec.ts` |
| TC-006-31 | 6 | The right code replaces /book with the confirmed page; a finished checkout is not reopened when /book comes back, and the form is empty | E2E | Must | PASSING | Spec 02 AC-45, AC-54. `booking-pages.spec.ts` |
| TC-006-32 | 6 | A wrong code, an expired code, a new code, a wait and no answer each keep the dialog open with their own message | E2E | Must | PASSING | Spec 02 AC-45. `booking-pages.spec.ts` |
| TC-006-33 | 6 | A checkout that is gone (410 or 404) offers "Start again" and keeps the stay and the form | E2E | Must | PASSING | Spec 02 AC-45. `booking-pages.spec.ts` |
| TC-006-34 | 6 | The code dialog cannot be closed while a verify or a new code request runs | E2E | Should | PASSING | Spec 02 AC-45. `booking-pages.spec.ts` |
| TC-006-35 | 6 | A dialog or a refusal of one stay never shows on another stay, and a late create answer opens no dialog on another page | E2E | Must | PASSING | Spec 02 AC-45, AC-55. `booking-pages.spec.ts` |
| TC-006-36 | 6 | No guest detail, checkout id or key reaches the address (except the confirmed path) or the browser storage | E2E | Must | PASSING | Trap in the build plan. `booking-pages.spec.ts` |
| TC-006-37 | 6 | The form posts when JavaScript is not ready, "Back to the room" keeps the stay, and no country is listed twice | E2E | Should | PASSING | Audit of Part 6. `booking-pages.spec.ts` |
| TC-006-38 | 6 | A sold-out stay shows the sold-out state and no form | E2E | Must | PASSING | Spec 02 AC-44. `booking-pages.spec.ts`; also checked by hand with a full inventory |
| TC-006-39 | 6 | After a refusal at verify, keyboard focus is on the message | E2E | Should | PASSING | Spec 02 AC-56. `booking-pages.spec.ts` |
| TC-006-40 | 6 | A guest books for real with a new email and the emailed code, and ends on the manage page with the banner | E2E | Must | PASSING | Spec 02 AC-47. `booking-flow.spec.ts`, nothing mocked; needs the backend and Mailpit; leaves one booking per run |
| TC-006-41 | 6 | The create answer holds the frozen total and its currency, also on a repeat after a price change, and the code dialog shows that total | Integration | Must | PASSING | Spec 02 AC-6, AC-45. CheckoutIntentTests; the dialog in `booking-pages.spec.ts` |
| TC-006-42 | 6 | A create, verify or new code request that never answers ends with the general message, and the dialog can be closed again | E2E | Should | PASSING | Audit 13 L-2. `booking-pages.spec.ts`, with the 30-second limit shortened |
| TC-006-43 | 6 | The form comes back filled, with the terms unticked, when the reload after a refusal could not show it | E2E | Should | PASSING | Spec 02 AC-55. `booking-pages.spec.ts`; also checked by hand with the database frozen |
| TC-006-44 | 6 | A guest who leaves while the code is checked still reaches the confirmed page, and the form they left comes back empty | E2E | Should | PASSING | Spec 02 AC-45. `booking-pages.spec.ts` |
| TC-006-45 | 6 | The reload after a refusal brings the new policy version id into the next request, and removes a pay option that is no longer offered | E2E | Must | PASSING | Spec 02 AC-55. `booking-pages.spec.ts`; the reload answer is changed in the browser |
| TC-006-46 | 6 | `/book` shows "Booking is not available" without a current policy version, and the retry state with the backend down, both without a form | E2E | Should | PASSING | Spec 02 AC-44. `legal-unpublished.spec.ts` (needs the demo rooms and every version dated in the future) and `legal-down.spec.ts` |
| TC-007-01 | 7 | Booking is refused unless terms, privacy policy and cancellation policy are accepted | Integration | Must | PASSING | Spec 02 AC-8, AC-13 at step 1: a missing version id is 400 (tc006_02 field matrix), an old or other-type one 409. The reservation copies the intent's ids in Part 3. CheckoutIntentTests |
| TC-007-02 | 7 | The accepted version of each document is stored with the reservation | Integration | Must | PASSING | Spec 02 AC-21: the reservation copies the intent's three version ids and `terms_accepted_at`. CheckoutVerifyTests tc009_02 |
| TC-007-03 | 7 | The legal list returns id, type, version and effective date of the current version of each document, no text, hash or URL; a future-dated version is hidden until its instant, then replaces the older one; a type with no version is left out; two rows with the same date give a stable answer | Integration | Must | PASSING | Spec 02 AC-1. LegalDocumentApiTests |
| TC-007-04 | 7 | One legal document returns its current version and text sections (with the table when present), no hash or URL; a file that changed after its row was stored is never served | Integration | Must | PASSING | Spec 02 AC-2. LegalDocumentApiTests, LegalDocumentReaderTests |
| TC-007-05 | 7 | An unknown, wrong-case or no-current-version document type returns 404 NOT_FOUND; both legal reads work signed out and a deeper path is not open | Integration | Must | PASSING | Spec 02 AC-2. LegalDocumentApiTests |
| TC-007-06 | 7 | The app does not start when a legal version row has no file or a wrong hash; the reader also refuses a file that is not JSON or has no sections | Integration | Must | PASSING | Spec 02 AC-3. LegalDocumentStartupTests boots the app; LegalDocumentCheckTests, LegalDocumentReaderTests |
| TC-007-07 | 7 | The legal file lookup does not depend on the JVM default locale (Turkish dotless i) | Unit | Should | PASSING | LegalDocumentReaderTests |
| TC-007-08 | 7 | The demo seed loads versions 0.1 and 1.0 of the three documents (1.0 is the one served), is safe to run again, and its hashes match the files; the test context has no seeded legal rows | Integration | Must | PASSING | Spec 02 AC-4. DemoSeedTests, LegalDocumentApiTests |
| TC-007-09 | 7 | With the backend down, `/legal/[doc]` shows the retry state (title, text, working "Try again"), still shows the three tabs and no document text, version or date; an unknown document is still a 404 | E2E | Must | PASSING | Spec 02 AC-5. frontend/e2e/legal-down.spec.ts, run with nothing on :8081 |
| TC-007-10 | 7 | No legal text or version remains in the frontend: the `Legal` messages hold page chrome only, and `features/legal/` and the page hold no section text, version or date | Unit | Must | PASSING | Spec 02 AC-5 (scope per plan decision D9). frontend/e2e/legal-down.spec.ts reads the files; needs no backend |
| TC-007-11 | 7 | `/legal/terms`, `/legal/privacy` and `/legal/cancellation` show the API's version 0.1, effective date December 1, 2026, and every section heading and paragraph of the backend file | E2E | Must | PASSING | Spec 02 AC-5. frontend/e2e/legal-pages.spec.ts, run with the backend on :8081 and the demo seed |
| TC-007-12 | 7 | The legal tabs link to the other documents and mark the open one; unknown slugs are a 404 with the backend up | E2E | Should | PASSING | Spec 02 AC-5. frontend/e2e/legal-pages.spec.ts, run with the backend on :8081 and the demo seed |
| TC-007-13 | 7 | A legal section with a table renders it with column headers, a focusable scroll region, and shows the retry state when a row does not match the columns | Manual | Should | PASSING | Checked by hand on 2026-12-20 against a throwaway database with a temporary `9.0` cancellation version holding a table: caption, `th scope="col"` headers and both rows render, and the scroll region takes keyboard focus with a visible ring. The privacy policy `1.0` is the first real table: TC-007-16 and TC-007-17 check it, so this check is covered by them for that table. Not checked: the retry state for a row that does not match its columns (the frontend schema refuses it, but no run has shown it) |
| TC-007-14 | 7 | With the backend up and no legal versions, each legal page shows the three tabs and a "not published yet" notice with a Privacy requests link, no version, date or retry button; an unknown slug is still a 404 | E2E | Should | PASSING | Spec 02 AC-5. frontend/e2e/legal-unpublished.spec.ts, run against a backend with no legal rows (Testcontainers, no demo seed): 3 passed. It skips when the backend is down or has versions: confirmed with the seeded backend. Also checked by hand: Tab after the tabs reaches the link with a visible focus ring |
| TC-007-15 | 7 | The backend refuses a legal file whose table has a row with too few or too many cells, or no columns, even when the hash matches | Unit | Should | PASSING | Spec 02 AC-2. LegalDocumentReaderTests (3 cases). Mutation check: with the check removed, the 3 cases fail |
| TC-007-16 | 7 | The shipped version 1.0 file of each document is read, the privacy retention table has two columns and nine rows of two cells, and the seed serves 1.0 as current | Integration | Should | PASSING | Spec 02 AC-2, AC-4. LegalDocumentReaderTests, DemoSeedTests. Mutation check: one changed byte in a 1.0 file stops the app from starting |
| TC-007-17 | 7 | `/legal/privacy` renders the retention table of version 1.0 with its caption, column headers, every row and a focusable scroll region | E2E | Should | PASSING | Spec 02 AC-5. frontend/e2e/legal-pages.spec.ts, against the seeded backend; also seen in the browser |
| TC-007-18 | 7 | Creating an intent with a legal version that is not current, of another type or not yet effective is 409 LEGAL_VERSION_CHANGED; with no current version of a type it is 503 BOOKING_UNAVAILABLE, which wins over a mismatch | Integration | Must | PASSING | Spec 02 AC-13. CheckoutIntentTests |
| TC-008-01 | 8 | Successful card payment creates a Pending reservation after the webhook arrives | Integration | Must | PASSING | Spec 03 AC-16, signed test events, real Stripe not called. StripeWebhookTests |
| TC-008-02 | 8 | Failed or abandoned payment leaves no reservation | Integration | Must | PASSING | Spec 03 AC-20. StripeWebhookTests |
| TC-008-03 | 8 | Checkout intents are deleted after completion or after 24 hours | Integration | Should | PASSING | Spec 02 AC-20, hourly job. CheckoutIntentTests, CheckoutIntentCleanupJobTests. Card intents (1c) use the same rule |
| TC-008-04 | 8 | Down payment of at least 30% of the grand total incl. taxes is accepted; below 30% is refused | Unit | Must | PASSING | Spec 03 AC-2. The server computes the amount and the client cannot send one. CardCheckoutIntentTests |
| TC-008-05 | 8 | Down payment is refused when the branch does not offer it | Integration | Must | PASSING | Spec 03 AC-3. CardCheckoutIntentTests |
| TC-008-06 | 8 | Down payment amount stays frozen; later changes adjust the balance, not the down payment | Integration | Should | NOT WRITTEN | The frozen amount is tested (Spec 03 AC-2, CardCheckoutIntentTests). Later changes to a reservation arrive in Phase 2 |
| TC-008-07 | 8 | No raw card number, expiry or CVV appears in any request, log or database column | Integration | Must | PASSING | Logs, stored payload and columns are tested (Spec 03 AC-14, AC-25: StripeWebhookTests, StripeClientGatewayTests), and the page has no card input of its own (`payment-pages.spec.ts`). The request check, for the card number, is in `card-booking-flow.spec.ts`, run by hand with real Stripe on 2026-12-25 |
| TC-008-08 | 8 | The same booking or payment request with the same idempotency key creates one reservation | Integration | Must | PASSING | TC-006-07 for the intent, Spec 03 AC-7 and AC-17 for the payment and the reservation. CardCheckoutIntentTests, StripeWebhookTests |
| TC-008-16 | 8 | The refund job sends each waiting refund once with its row id; an outage leaves it for the next run, a refusal marks it FAILED | Integration | Must | PASSING | Spec 03 AC-29, AC-31. RefundJobTests, StripeClientGatewayTests, CheckoutIntentCleanupJobTests (its lock) |
| TC-008-17 | 8 | Refund events finish a refund once, find a row whose Stripe id was not saved yet, and a failure is final | Integration | Must | PASSING | Spec 03 AC-30 to AC-32. StripeWebhookTests |
| TC-008-18 | 8 | The confirmed page asks every 2 seconds for 60 seconds, then offers Try again; it claims the link once, and shows room gone and failed calls | E2E | Must | PASSING | Spec 03 AC-37 to AC-40. `manage-pages.spec.ts` |
| TC-008-19 | 8 | `/book/payment` shows the server's amount and Stripe's form, sends one payment for a double click, and has a state for a declined card and for each refusal | E2E | Must | PASSING | Spec 03 AC-46 to AC-48, AC-50 to AC-52. `payment-pages.spec.ts`, with a stand-in for Stripe.js |
| TC-008-20 | 8 | Every page has the content policy; the real Stripe.js loads under it and another script host is blocked | E2E | Must | PASSING | Spec 03 AC-43. `payment-pages.spec.ts` |
| TC-008-21 | 8 | Stripe's test cards: paid, declined then paid, and 3-D Secure, each ending on the manage page | E2E | Must | PASSING | Spec 03 AC-47 to AC-49. `card-booking-flow.spec.ts`, 3 of 3 on 2026-12-25. Run by hand: it needs Stripe test keys and `stripe listen --latest` |
| TC-008-22 | 8 | A payment without a booking: the guest gets one email and sees it on the page, branch staff and Super Admins get one notice; money already returned or disputed is never booked | Integration | Must | PASSING | Spec 08 AC-14 to AC-16, AC-30. StripeWebhookTests, CheckoutIntentTests; the page in `manage-session-pages.spec.ts`; also tried by hand with Stripe test payments |
| TC-008-23 | 8 | The checkout clean-up closes an open payment before it deletes the checkout, and books a paid one whose event never came | Integration | Must | PASSING | Spec 08 AC-15. StripeWebhookTests, CheckoutIntentTests; also tried by hand |
| TC-008-24 | 8 | After repeated Stripe failures calls fail at once, then a few are tried; a call over the limit fails at once; a refused card never counts as a failure | Integration | Must | PASSING | Spec 08 AC-17, AC-18. StripeClientGatewayTests; also tried by hand with Stripe unreachable |
| TC-009-01 | 9 | Pay after checkout is offered only when the branch allows it and the email has no outstanding balance | Integration | Must | PASSING | Spec 02 AC-10, AC-11 at step 1; balance details in TC-022-01. The re-check at verify is TC-006-12. CheckoutIntentTests, CheckoutVerifyTests |
| TC-009-02 | 9 | A correct 6-digit email code creates a Pending reservation | Integration | Must | PASSING | Spec 02 AC-21: one transaction books a Pending online pay-after-checkout reservation with its nights, tax lines and `booked_rooms`, completes the intent, uses the code, queues the confirmation email and writes a guest audit entry. CheckoutVerifyTests |
| TC-009-03 | 9 | The code expires after 10 minutes | Unit | Must | PASSING | Spec 02 AC-23. EmailCodeTests with MutableClock; the test is Integration |
| TC-009-04 | 9 | A wrong code can be retried; the correct code still works within 10 minutes while fewer than 5 wrong guesses were made | Integration | Must | PASSING | Spec 02 AC-23. EmailCodeTests; through the verify endpoint, CheckoutVerifyTests |
| TC-009-05 | 9 | Code verification is rate limited per email and IP | Integration | Must | PASSING | Spec 02 AC-24: the eleventh verify for one IP and email together is 429 with Retry-After; another IP, or another email from the same IP, is not blocked, and the window frees it. CheckoutVerifyTests with MutableClock. In addition to the per-code and per-intent limits (TC-009-07, TC-009-08) |
| TC-009-06 | 9 | A third active unpaid reservation by the same email is refused; staff bookings are exempt | Integration | Must | PASSING | The guest part: at step 1 (Spec 02 AC-12: CheckoutIntentTests tc009_06_*), again at verify (TC-006-12), and two verifies of one email at once give one booking (AC-28, CheckoutVerifyTests). The staff exemption: Spec 10 AC-6, StaffBookingTests |
| TC-009-07 | 9 | The 5th wrong guess revokes the code; the correct code is refused afterwards and a new code is needed | Integration | Must | PASSING | Spec 02 AC-23. EmailCodeTests, including 8 wrong guesses at once; through the verify endpoint, CheckoutVerifyTests |
| TC-009-08 | 9 | A fourth code request for the same checkout intent within 15 minutes is refused; a new code revokes the old one | Integration | Must | PASSING | Spec 02 AC-18. EmailCodeTests, CheckoutIntentTests |
| TC-009-09 | 9 | The email code has 6 digits, `guest_tokens` holds only its keyed hash, no response returns it, and the code email goes to the guest with the code and its life, after which the stored copy is cleared | Integration | Must | PASSING | Spec 02 AC-17 as amended 2026-12-23 (the raw code may sit in `email_outbox.params` until the email leaves). EmailCodeTests, CheckoutIntentTests |
| TC-009-10 | 9 | No code and no code hash appear in the logs while codes are issued, replaced, guessed wrong, used and emailed | Integration | Must | PASSING | Spec 02 AC-17. EmailCodeTests with OutputCaptureExtension |
| TC-009-11 | 9 | A code is used once; a used-up code rolled back with its transaction is live again; a wrong guess is kept even when the caller's transaction rolls back; failing uses that hold every pool connection still answer CODE_EXPIRED | Concurrency | Must | PASSING | Spec 02 AC-25 (code stays valid on a refusal); audit 10 L-2. EmailCodeTests, EmailCodePoolTests |
| TC-009-12 | 9 | `app.booking.max-code-guesses` must be 1 to 5 (`guest_tokens.attempts` CHECK 0 to 5); 0 or 6 stops startup | Unit | Should | PASSING | AppPropertiesTests |
| TC-015-01 | 15 | Guest pays the remaining balance online; payment status becomes Paid | Integration | Must | PASSING | Spec 04 AC-11, AC-16: the exact balance is charged, and the success event marks it paid once. BalancePaymentTests. Stripe is replaced; also checked by hand with real Stripe test cards on 2026-12-25 |
| TC-015-02 | 15 | A down payment guest pays only the difference after a staff change | Integration | Should | NOT WRITTEN |  |
| TC-015-03 | 15 | A reload, a second tab or two calls at once get the same open payment, and it counts nowhere as paid | Concurrency | Must | PASSING | Spec 04 AC-12, AC-15. BalancePaymentTests |
| TC-015-04 | 15 | A paid balance whose event never came is recorded at the next payment start; the job settles the open payments of Cancelled and No Show bookings, and refunds each once | Integration | Must | PASSING | Added after the review of 1d. BalancePaymentTests, with Stripe replaced; also checked by hand with real Stripe on 2026-12-26 |
| TC-015-05 | 15 | `/manage/payment` reads the booking again before it charges, never charges a closed booking, says "You were not charged" only when that is certain, and keeps the token out of the address | E2E | Must | PASSING | Spec 04 AC-27 to AC-31. `manage-payment-pages.spec.ts`, with Stripe.js replaced |
| TC-022-01 | 22 | A guest with an outstanding balance cannot start a new booking at any branch | Integration | Must | PASSING | Spec 02 AC-11 at step 1. CheckoutIntentTests, OutstandingBalanceTests (any branch; settled and written off pass; case-insensitive; the message reveals nothing). The re-check at verify is TC-006-12 (CheckoutVerifyTests) |

## Guest: Manage, Cancel and History

Scope items: 10, 11, 12, 13, 14, 16, 18, 19, 20

| ID | Scope | Case | Type | Priority | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TC-010-01 | 10 | Reservation page shows the correct status: Pending, Approved, Cancelled or No Show | E2E | Must | NOT WRITTEN |  |
| TC-011-01 | 11 | Confirmation email is sent with the private manage link | Integration | Must | PASSING | Spec 02 AC-34: the email goes to the guest with the reservation number and a link whose token is a live manage token of the booking; the stored link is cleared once sent. CheckoutVerifyTests with a mocked mail sender; Mailpit in dev |
| TC-011-02 | 11 | Approval, cancellation, refund and charge-added emails are sent on the matching event | Integration | Should | PASSING | Approval: DeskActionTests (Spec 06 AC-15). Cancellation by the guest (TC-014-08) and by staff, and No Show: DeskActionTests (AC-20, AC-21). No Show and Pending expiry by the job: OverdueBookingTests (AC-27). Each closing email states the refund. The charges are told in the bill email at check-out and after a void: ChargeCheckOutTests (Spec 09 AC-9) |
| TC-011-03 | 11 | Check-in reminder is queued around 09:00 branch time for tomorrow's arrivals; review request is sent after checkout | Integration | Should | NOT WRITTEN | Controllable clock |
| TC-011-04 | 11 | When SMTP is down, emails wait in the outbox and retry; booking still works | Integration | Should | PASSING | Spec 02 AC-34: with the mail server refusing, verify still books and the confirmation email stays PENDING after its first attempt. CheckoutVerifyTests; retry timing in EmailOutboxTests |
| TC-011-05 | 11 | Emails are sent in the guest's language | Integration | Should | NOT WRITTEN |  |
| TC-011-06 | 11 | Booking codes and reset links are sent before other emails that have waited longer | Integration | Must | PASSING | `EmailOutboxTests` |
| TC-011-07 | 11 | A closing email does not say that nothing was charged when a payment went through and is disputed or was charged back | Integration | Must | PASSING | `CancelBookingTests` |
| TC-011-08 | 11 | The guest gets one email when a card refund fails, also for a payment without a booking; none when the money was already returned | Integration | Must | PASSING | `StripeWebhookTests`, `RefundJobTests`, `RepeatRefundTests` (`refundFailedEmail_...`). The rendered email was checked. Stripe is replaced; also checked by hand with real Stripe on 2026-12-28 |
| TC-012-01 | 12 | A valid manage token shows the booking; a wrong token or another reservation's token is refused | Integration | Must | PASSING | Spec 02 AC-36, AC-37: exactly the agreed fields, no guest name, email, phone or id; a missing, empty, malformed, unknown, revoked or other-purpose token gets the same 404. ManageBookingTests |
| TC-012-02 | 12 | The manage link works until 30 days after checkout and is refused after | Integration | Must | PASSING | Spec 02 AC-38: works one second before the expiry, refused at it and after. ManageBookingTests with MutableClock |
| TC-012-03 | 12 | The confirmation page shows no data when opened by reservation number | Integration, E2E | Must | PASSING | Backend: Spec 02 AC-40, the reservation number opens nothing as a token, a query parameter or a path (ManageBookingTests). Page: AC-43, a reservation number in the address shows the unknown message without a call, and no refused claim shows booking data (`manage-pages.spec.ts`) |
| TC-012-04 | 12 | Tokens are stored hashed and never appear in logs, Sentry or PostHog on /manage and /history | Integration | Must | NOT WRITTEN | The issuing part is written and passing (Spec 02 AC-35: both manage tokens of a booking are stored as SHA-256 only, expire at the end of the check-out date plus 30 days in branch time, and neither reaches the logs through verify, claim and sending; CheckoutVerifyTests). The /manage part is also passing: the token of a valid, revoked, unknown, blocked, expired or refused (400) link never reaches the logs (ManageBookingTests; ErrorDispatchTests for a header line Tomcat itself refuses). In the browser the token is in no request URL, body or page title, only in the header (AC-50, `manage-pages.spec.ts`). The cancel and balance payment calls of 1d are also passing (Spec 04 AC-23; CancelBookingTests, BalancePaymentTests), and `/manage/payment` has the token in the tab's storage and the header only (`manage-payment-pages.spec.ts`). The /history part of 1e is also passing (Spec 05 AC-7, AC-21, AC-24, AC-29: BookingHistoryLinkTests, BookingHistoryTests, `history-pages.spec.ts`, `manage-session-pages.spec.ts`). Sentry and PostHog wait for later |
| TC-012-06 | 12 | The first 10 wrong manage links from one IP in 15 minutes are 404, then every request from it is 429 with Retry-After, valid links included, until the window ends; valid links never use an attempt, other IPs are not affected, and parallel wrong links never get more than 10 answers of 404 | Concurrency | Must | PASSING | Spec 02 AC-39. A token header with control characters is 400 and never counts (AC-37). ManageBookingTests with MutableClock |
| TC-012-07 | 12 | A manage link still shows the booking, with its names, after the branch, the room type or the theme becomes inactive | Integration | Must | PASSING | Spec 02 AC-48. ManageBookingTests |
| TC-012-08 | 12 | The manage view takes its prices from the reservation's own rows: a later room price or tax change alters nothing, nights are grouped by rate in night order, tax lines keep the quote's order | Integration | Must | PASSING | Spec 02 AC-36. ManageBookingTests |
| TC-012-09 | 12 | The manage page shows the booking from the answer only; Invoice says "not available yet" and calls nothing; a Cancelled or No Show booking turns Pay balance and Cancel off and says why | E2E | Must | PASSING | Spec 02 AC-41, AC-51. `manage-pages.spec.ts`. Pay balance and Cancel work since 1d: TC-015-05, TC-014-09 |
| TC-012-10 | 12 | The confirmed page claims the link once and opens the booking with the banner; the banner is gone after a reload; the skip link and a second pasted link keep the right booking open | E2E | Must | PASSING | Spec 02 AC-42, AC-43. `manage-pages.spec.ts`; also run by hand against a real backend and Mailpit |
| TC-012-11 | 12 | A wrong link, the attempt limit and a failed request each show their own state; a malformed link makes no call, and a wrong link is never repeated by itself | E2E | Must | PASSING | Spec 02 AC-49. `manage-pages.spec.ts` |
| TC-013-01 | 13 | History-link request emails a link only to that address; link is valid 30 days | Integration | Must | PASSING | Spec 05 AC-1 to AC-5, AC-8. An address with no booking gets the same answer and no email. Asking for a link ends no other (Spec 08 AC-7). BookingHistoryLinkTests |
| TC-013-02 | 13 | History page lists only bookings under that email | Integration | Must | PASSING | Spec 05 AC-10 to AC-14. Every status, branch and source; eight fields and no guest details; a dead or other-purpose token gets the same 404. BookingHistoryTests |
| TC-013-03 | 13 | A history session lasts a fixed 30 minutes and opens view, cancel and payment only for a booking under its own address | Integration | Must | PASSING | Spec 05 AC-16 to AC-20. A number alone opens nothing, and a manage token that is sent decides alone. BookingHistoryTests |
| TC-013-04 | 13 | Wrong history links, history sessions and manage links from one IP share the 10 attempts in 15 minutes, also in parallel; valid ones use none | Concurrency | Must | PASSING | Spec 05 AC-15. BookingHistoryTests with MutableClock |
| TC-013-05 | 13 | `/history` shows one message for every address; `/history/bookings` lists the bookings in pages, and shows its own state for a dead link, the limit, a failure and an empty list; a dead link is not repeated by itself | E2E | Must | PASSING | Spec 05 AC-22 to AC-28. `history-pages.spec.ts`; also run by hand against a real backend and Mailpit |
| TC-013-06 | 13 | A booking opened from the list can be viewed, cancelled and paid on the manage pages; an ended session shows its own state and is not repeated; manage links work as before | E2E | Must | PASSING | Spec 05 AC-29 to AC-32. `manage-session-pages.spec.ts`; also run by hand against a real backend: view, a balance paid with a Stripe test card, cancel and refund |
| TC-013-07 | 13 | One IP can start 30 history sessions in 15 minutes, also in parallel; the next is 429 and stores nothing, while the list, the manage calls and other IPs still work | Concurrency | Must | PASSING | Spec 05 AC-16. BookingHistoryTests with MutableClock |
| TC-013-08 | 13 | A new history code stops the waiting email of the earlier one, and a failed send does not bring a stopped email back | Integration | Must | PASSING | Spec 08 AC-8; until then for links (Spec 05 AC-4). HistoryCodeTests, EmailOutboxTests |
| TC-013-09 | 13 | After a card booking in a tab that held a private link, Back never shows the link in a document with Stripe's script, and `/book` is empty once the confirmed page has opened | E2E | Must | PASSING | Review of Phase 1e, third Minor. `payment-pages.spec.ts`; also run in real Chrome with its back-forward cache on |
| TC-013-10 | 13 | The history opens only with an emailed code: 10 minutes, 5 guesses per code, 15 per link, 3 codes in 15 minutes; the right code ends every other link and session of the address; a link alone shows no booking | Concurrency | Must | PASSING | Spec 08 AC-7 to AC-11. HistoryCodeTests, HistoryCodeMigrationTests |
| TC-013-11 | 13 | The page of a history link sends nothing before the guest asks for a code; resend, wrong and expired codes, a dead link and an ended session each show their own state | E2E | Must | PASSING | Spec 08 AC-29. `history-pages.spec.ts`, `manage-session-pages.spec.ts`; also tried by hand with Mailpit |
| TC-014-01 | 14 | Guest cancels a Pending reservation: full automatic refund, no fee | Integration | Must | PASSING | Spec 04 AC-1, AC-5. CancelBookingTests |
| TC-014-02 | 14 | Guest cancels an Approved reservation: room and nights are released | Integration | Must | PASSING | Spec 04 AC-1, AC-4: the nights can be booked again. The room id and the approval stay on the row; a Cancelled row does not block the room (exclusion constraint). CancelBookingTests |
| TC-014-03 | 14 | Cancelling on the check-in date before check-in is allowed with a full refund | Integration | Must | PASSING | Spec 04 AC-2: at 23:59:59 branch time. No free-cancellation window. CancelBookingTests |
| TC-014-04 | 14 | Stripe payments refund to the card, newest payment first; cash, transfer and external card get a Pending refund | Integration | Must | PASSING | Spec 04 AC-5: the refund job sends only the card refunds. CancelBookingTests |
| TC-014-06 | 14 | Two cancellations at once release the nights once and refund once; a failure at the last write keeps nothing | Concurrency | Must | PASSING | Spec 04 AC-7, AC-8. CancelBookingTests |
| TC-014-07 | 14 | Cancelling with an open balance payment closes it at Stripe first; a charge that already went through, or succeeds later, is recorded and refunded once; a payment start that loses closes its own payment | Concurrency | Must | PASSING | Spec 04 AC-18 to AC-21. BalancePaymentTests, with Stripe replaced |
| TC-014-08 | 14 | The cancellation email gives the number and the refund, or says nothing was charged; with a card payment still open it says that a payment that went through is refunded | Integration | Must | PASSING | Spec 04 AC-9. CancelBookingTests, BalancePaymentTests |
| TC-014-09 | 14 | The Cancel dialog sends one request for a double click and shows the refund; a refused call keeps the booking, and without a clear answer the page never says the booking was not cancelled | E2E | Must | PASSING | Spec 04 AC-24 to AC-26. `manage-pages.spec.ts` |
| TC-014-10 | 14 | `/manage` says which amount could not be refunded to the card, for a closed booking and after an early check-out, until staff send it again or record it; not when the money was already returned | E2E | Must | PASSING | `manage-pages.spec.ts`, `manage-session-pages.spec.ts`. The amounts of the API: CancelBookingTests, CheckOutTests, DeskActionTests, RepeatRefundTests, RecordRefundTests, ManageBookingTests, BookingHistoryTests (`manageFailedRefund_...`). Stripe is replaced; also checked by hand with real Stripe on 2026-12-28, for a cancelled booking, a No Show, an early check-out, a refund recorded as cash and money returned before |
| TC-016-01 | 16 | Invoice and receipt PDF show correct amounts, taxes and currency | Integration | Should | NOT WRITTEN |  |
| TC-018-01 | 18 | A review can only be left after checkout | Integration | Could | NOT WRITTEN |  |
| TC-019-01 | 19 | Marketing consent is stored separately and can be withdrawn | Integration | Should | NOT WRITTEN | The booking part is written and passing (Spec 02 AC-29: opting in at booking writes one granted `BOOKING` row with the reservation, the privacy version, IP and browser; not opting in writes none; CheckoutVerifyTests). Withdrawal waits for its feature |
| TC-020-01 | 20 | Data export request returns the guest's data as a file | Integration | Could | NOT WRITTEN |  |
| TC-020-02 | 20 | Cancel after check-in, after checkout, or on a Cancelled or No Show booking is refused | Integration | Must | PASSING | `CancelBookingTests` (Spec 04 AC-3), for the guest's own cancel; staff cancel is TC-026-04 |

## Staff: Sign In and Accounts

Scope items: 21, 46, 57

| ID | Scope | Case | Type | Priority | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TC-021-01 | 21 | Valid sign-in sets httpOnly Secure cookies; access token lasts 15 minutes, refresh token 7 days | Integration | Must | PASSING | `AuthFlowTests` |
| TC-021-02 | 21 | 5 failed sign-ins within 15 minutes of the first failure lock the account for 30 minutes; during the lock the right and wrong password get the same `INVALID_CREDENTIALS`, and those attempts do not count or move the lock | Integration | Must | PASSING | `AuthFlowTests`, `EmployeeSignInRulesTests`; controllable clock |
| TC-021-03 | 21 | A password reset does not clear the lock | Integration | Must | PASSING | `PasswordFlowTests` |
| TC-021-04 | 21 | The 6th sign-in attempt in 15 minutes for the same IP and email returns 429 | Integration | Must | PASSING | `AuthFlowTests` |
| TC-021-05 | 21 | Refresh token rotates; reusing an old refresh token ends the session family | Integration | Must | PASSING | `AuthFlowTests` |
| TC-021-06 | 21 | Login logs contain no password and no typed email | Integration | Must | PASSING | `AuthFlowTests` |
| TC-021-07 | 21 | A state-changing request without the CSRF token is refused | Integration | Must | PASSING | `AuthFlowTests`, `CsrfDoubleSubmitTests`, `PasswordFlowTests` (forgot and set password) |
| TC-021-08 | 21 | Password of 8 to 64 characters is accepted; 7 and 65 are refused | Unit | Must | PASSING | `StaffPasswordTests` |
| TC-021-09 | 21 | Password reset link expires after 10 minutes | Unit | Must | PASSING | `PasswordFlowTests` (integration, controllable clock; 1 second before works, exactly 10 minutes refused) |
| TC-021-21 | 21 | Forgot password gives known and unknown emails the same answer (202, no body) | Integration | Must | PASSING | `PasswordFlowTests` |
| TC-021-22 | 21 | Forgot password: the 4th request per email and the 6th per IP in 15 minutes get 429 with `Retry-After` | Integration | Must | PASSING | `PasswordFlowTests`; controllable clock for the window |
| TC-021-23 | 21 | Only an Active account gets a reset link; Pending, Suspended and Deactivated get none | Integration | Must | PASSING | `PasswordFlowTests` |
| TC-021-24 | 21 | A new reset request makes the old reset link stop working | Integration | Should | PASSING | `PasswordFlowTests` |
| TC-021-25 | 21 | A completed reset ends every session of that person and writes `PASSWORD_RESET_COMPLETED` with the employee as actor | Integration | Must | PASSING | `PasswordFlowTests` |
| TC-021-26 | 21 | A reset link is refused once the account is no longer Active (`TOKEN_INVALID`) | Integration | Must | PASSING | `PasswordFlowTests` |
| TC-021-27 | 21 | Sign-in uses the same password rule; a password outside it gets 400 and does not count toward the lock | Integration | Must | PASSING | `PasswordFlowTests` |
| TC-021-28 | 21 | Forgot password refuses a value that is not one email address (audit L-7) | Integration | Should | PASSING | `PasswordFlowTests` |
| TC-021-29 | 21 | A password over 72 UTF-8 bytes is refused even within 64 characters; an emoji counts as one character | Unit | Must | PASSING | `StaffPasswordTests` (audit L-3) |
| TC-021-30 | 21 | Two reset requests for one person at the same moment leave one live link and one waiting email | Concurrency | Should | PASSING | `PasswordFlowTests` (both requests wait on the employee row lock) |
| TC-021-31 | 21 | One link submitted twice at the same moment works once; the other gets `TOKEN_INVALID` | Concurrency | Must | PASSING | `PasswordFlowTests` (both requests wait on the employee row lock) |
| TC-021-32 | 21 | Only sign-in replaces the CSRF token: later requests keep it, and the token from before sign-in is refused | Integration | Must | PASSING | `CsrfDoubleSubmitTests`. Before the fix of 2026-12-27, a POST sent beside a GET sometimes got 403 |
| TC-021-33 | 21 | A sign-in, sign-out or account switch reaches every tab; a tab of another employee drops its data and sends nothing more; a page the browser restores shows no guest data first | E2E | Must | PASSING | Spec 08 AC-22, AC-31. `desk-follow-ups.spec.ts`; also tried by hand in several tabs |
| TC-021-34 | 21 | Signing in again in the same browser after the access token expired ends the old session; a refused sign-in leaves it alone; a sign-out after the access token expired ends it too | Integration | Must | PASSING | `AuthFlowTests`, with a cookie jar that follows Path and Max-Age as a browser does |
| TC-021-35 | 21 | Every text field of every request refuses a zero character and an unpaired surrogate, so PostgreSQL never stores "?" for it; passwords and link tokens are only hashed | Unit | Must | PASSING | `StorableTextTests`; over HTTP for the guest email in `CheckoutIntentTests` (report 22, L-4) |
| TC-021-36 | 21 | The 6th sign-in attempt in 15 minutes from one IP returns 429 whatever the email is; another IP is not stopped | Integration | Must | PASSING | `AuthFlowTests` |
| TC-021-37 | 21 | Forgot password: an IP over its limit uses up no requests of the emails it names | Integration | Must | PASSING | `PasswordFlowTests` |
| TC-021-38 | 21 | Set password with an unknown link is refused before the password is hashed | Unit | Must | PASSING | `auth.PasswordServiceTests` |
| TC-021-39 | 21 | Forgot password: every allowed request takes at least 500 ms, for a known, a suspended and an unknown email | Integration | Should | PASSING | `PasswordFlowTests` |
| TC-046-01 | 46 | Manager invites by email; account stays Pending until the password is set | Integration | Must | PASSING | Spec 12 AC-5. `StaffAccountTests` |
| TC-046-02 | 46 | Opening the invitation link does not use it up; submitting the password does | Integration | Must | PASSING | `PasswordFlowTests` (invitation from the seed; a refused password leaves the link alive) |
| TC-046-03 | 46 | Expired (48 hours), used and cancelled invitation links are refused | Integration | Must | PASSING | `PasswordFlowTests`: expired in `tc046_03`, used in `tc046_02`, replaced in `tc046_04`, unknown token in `tc046_03` |
| TC-046-04 | 46 | Resending an invitation makes the old link stop working | Integration | Should | PASSING | `PasswordFlowTests` (seed re-run; the old waiting email is cancelled, audit L-4); `StaffAccountTests` (resend by a Manager, Spec 12 AC-8) |
| TC-046-05 | 46 | Suspending or deactivating an account blocks sign-in and ends its sessions | Integration | Must | PASSING | Spec 12 AC-15, AC-17. `StaffAccountChangeTests`, `StaffStatusEdgeTests` |
| TC-046-06 | 46 | Manager can invite only Receptionists and Supervisors of their own branch | Integration | Must | PASSING | Spec 12 AC-6. `StaffAccountTests` |
| TC-046-07 | 46 | Role changes by a Manager go up to Supervisor only | Integration | Must | PASSING | Spec 12 AC-12. `StaffAccountChangeTests` |
| TC-046-08 | 46 | An invitation link is refused once the account is no longer Pending (`TOKEN_INVALID`) | Integration | Must | PASSING | `PasswordFlowTests` |
| TC-046-09 | 46 | A Manager lists only the Receptionists and Supervisors of their branch; lower roles get 403, signed out gets 401 | Integration | Must | PASSING | Spec 12 AC-1. `StaffAccountTests` |
| TC-046-10 | 46 | The staff list searches by name or email, filters by role, and shows each person on one page only | Integration | Should | PASSING | Spec 12 AC-2. `StaffAccountTests` |
| TC-046-11 | 46 | An account outside a Manager's reach is 404 and unchanged; the own account is 403 `OWN_ACCOUNT` | Integration | Must | PASSING | Spec 12 AC-3, AC-4. `StaffAccountTests` (resend), `StaffAccountChangeTests` (edit and status) |
| TC-046-12 | 46 | An address with an account in any status is refused with `EMAIL_ALREADY_USED`; two invitations at once give one account | Concurrency | Must | PASSING | Spec 12 AC-7. `StaffAccountTests` |
| TC-046-13 | 46 | An invitation is resent only while the account is Pending and at most once a minute, also for two resends at once | Concurrency | Must | PASSING | Spec 12 AC-8, AC-9. `StaffAccountTests` (both wait on the employee row lock) |
| TC-046-14 | 46 | A new role or branch ends every session of the person; a new name or phone ends none | Integration | Must | PASSING | Spec 12 AC-10, AC-13. `StaffAccountChangeTests` |
| TC-046-15 | 46 | An edit of an account that someone else changed is refused and saves nothing; a sign-in in between is no change | Concurrency | Must | PASSING | Spec 12 AC-14. `StaffAccountChangeTests`, `StaffEditEdgeTests` |
| TC-046-16 | 46 | The email changes only while the account is Pending; the old link stops and the new address gets one at once | Integration | Must | PASSING | Spec 12 AC-11. `StaffAccountChangeTests`, `StaffEditEdgeTests` |
| TC-046-17 | 46 | Suspend, Reactivate and Deactivate work only on their statuses; Reactivate brings no session or link back | Integration | Must | PASSING | Spec 12 AC-16 to AC-18. `StaffAccountChangeTests`, `StaffStatusEdgeTests` |
| TC-046-18 | 46 | A refresh, sign-in or sign-out at the same moment as a role change, suspension, deactivation or password reset leaves no live session | Concurrency | Must | PASSING | Spec 12 AC-19. `StaffSessionEdgeTests`, `StaffAccountChangeTests`, `PasswordFlowTests` |
| TC-046-19 | 46 | A staff name with half of an emoji (an unpaired surrogate) is refused and nothing is saved | Integration | Should | PASSING | `StaffInvitationEdgeTests`, `StaffEditEdgeTests`. |
| TC-046-20 | 46 | The Staff page of a Manager shows the real accounts of the branch, searched and paged by the server, with no "Sample data" label; names and emails never reach a URL | E2E | Must | PASSING | Spec 12 AC-21. `staff-accounts.spec.ts`, `staff-accounts-list.spec.ts` |
| TC-046-21 | 46 | Each row offers only the actions of its status; each action sends what the server wants, and the list shows the result | E2E | Must | PASSING | Spec 12 AC-22. `staff-accounts.spec.ts`, `staff-accounts-status.spec.ts` |
| TC-046-22 | 46 | Edit warns that a new role or branch signs the person out; Deactivate says that it is final, that the email is used up, and to suspend people who may return | E2E | Must | PASSING | Spec 12 AC-23. `staff-accounts.spec.ts` |
| TC-046-23 | 46 | Every refusal has its own text and keeps what was typed; the cooldown says when to try again | E2E | Must | PASSING | Spec 12 AC-24. `staff-accounts.spec.ts`, `staff-accounts-status.spec.ts`, `staff-accounts-person.spec.ts` |
| TC-046-24 | 46 | After a lost answer the page says to check the list, also after a second try, and never that nothing was saved | E2E | Must | PASSING | Spec 12 AC-24. `staff-accounts.spec.ts`, `staff-accounts-status.spec.ts` |
| TC-046-25 | 46 | An account that someone else changed: untouched fields take the new values, typed ones stay, and a second Save works | E2E | Must | PASSING | Spec 12 AC-14, AC-24. `staff-accounts.spec.ts`, `staff-accounts-person.spec.ts` |
| TC-046-26 | 46 | Save without a change says that there was nothing to save | E2E | Should | PASSING | `staff-accounts.spec.ts` |
| TC-046-27 | 46 | Two people with the same name can be told apart by their button names and in a warning | E2E | Should | PASSING | `staff-accounts.spec.ts` |
| TC-057-05 | 57 | "Users" shows everyone with their branch and filters by role; the Staff page of a branch works the same, shows only that branch and fills it in for an invitation | E2E | Must | PASSING | Spec 12 AC-21. `staff-accounts.spec.ts`, `staff-accounts-list.spec.ts` |
| TC-057-06 | 57 | A Super Admin's own row has its actions off, with the reason | E2E | Must | PASSING | Spec 12 AC-22. `staff-accounts.spec.ts` |
| TC-057-04 | 57 | Two Super Admins who suspend each other at the same moment leave one active | Concurrency | Must | PASSING | Spec 12 AC-4. `StaffAccountChangeTests` |
| TC-057-01 | 57 | Super Admin manages employees of every branch, including Managers and Super Admins | Integration | Must | PASSING | `StaffAccountTests` (list and invite), `StaffAccountChangeTests` (edit), `StaffStatusEdgeTests` (status) |
| TC-057-02 | 57 | First Super Admin is created by the seed script | Manual | Should | MANUAL-PASSED | Run by hand by the developer on 2026-12-05 (command, invitation email, set password, sign-in); service side also in `PasswordFlowTests` |
| TC-057-03 | 57 | The seed command is refused unless the email belongs to a Pending Super Admin | Integration | Must | PASSING | `PasswordFlowTests` (Active Super Admin, Pending Receptionist) |

## Staff: Reservations and Changes

Scope items: 22, 23, 24, 25, 26, 27, 34

| ID | Scope | Case | Type | Priority | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TC-022-02 | 22 | Walk-in and phone reservations are created straight away as Pending | Integration | Must | PASSING | Spec 10 AC-1 to AC-5 and AC-7 to AC-10. StaffBookingTests and StaffBookingEdgeTests: every role and branch, the server's price and the amount due of each option, the stay rules and the last room, the balance block, the terms tick, one booking for a repeated key, the audit entry of a booking and of a refused balance, and the email without the guest's name, link and notice. The dialog (AC-15 to AC-17, AC-19): `desk-new-booking.spec.ts` and `desk-new-booking-edges.spec.ts`, for every role, each refusal, a lost answer with the same key, a price that changes before saving, and the keyboard |
| TC-022-03 | 22 | Staff bookings are exempt from the 2 unpaid reservations per email limit | Integration | Must | PASSING | Spec 10 AC-6. StaffBookingTests |
| TC-023-01 | 23 | Search by reservation number, guest name, email or date returns only own-branch results | Integration | Must | PASSING | `StaffReservationTests` (Spec 06 AC-2, AC-3); the date filter works on the check-in date |
| TC-023-02 | 23 | On all four role pages the Pending queue, the reservations, the booking details and the notices show API data only, with loading, empty and error states; a refresh that fails keeps the old rows and says so | E2E | Must | PASSING | Spec 06 AC-29. `desk-pages.spec.ts` with mocked calls; also run by hand against a real backend |
| TC-023-03 | 23 | Unbuilt desk sections and actions say "not available yet", and every other staff section on sample data says "Sample data" | E2E | Must | PASSING | Spec 06 AC-30, AC-31. `desk-pages.spec.ts`. The actions that work have their dialogs since Part 6 (TC-026-05, TC-027-08, TC-034-07) |
| TC-023-04 | 23 | The Super Admin branch filter lists the real branches; "All" asks for a branch and sends no booking request; a late answer of the former branch is not shown | E2E | Must | PASSING | Spec 06 AC-32. `desk-pages.spec.ts` |
| TC-023-05 | 23 | Search text goes in the request body and never into the address or the browser's storage | E2E | Must | PASSING | Spec 06 AC-33. `desk-pages.spec.ts` |
| TC-023-06 | 23 | When another person signs in on the same tab, no booking and no search text of the former person is shown; a page the browser restores after sign-out is loaded again | E2E | Must | PASSING | Audit and review of Spec 06 Part 5. `desk-pages.spec.ts`; Back after sign-out also by hand in Chrome, not in Safari or Firefox |
| TC-023-07 | 23 | A double click or a second Enter sends one request; after a timeout or a lost connection the page says that the result is not known, loads the booking again and does not send again | E2E | Must | PASSING | Spec 06 AC-35. `desk-actions.spec.ts` |
| TC-023-08 | 23 | Every desk dialog works with the keyboard alone, and the focus goes back afterwards, also when the row has left the list | E2E | Must | PASSING | Spec 06 AC-37. `desk-actions.spec.ts` |
| TC-023-09 | 23 | The result of a desk action stays in a message until it is closed or replaced, and no table cell covers another at 320 to 1440 pixels | E2E | Must | PASSING | Spec 08 AC-23, AC-24. `desk-actions.spec.ts`, `desk-follow-ups.spec.ts` |
| TC-024-01 | 24 | Dates and guest count can be changed while Pending or Approved; refused when Cancelled or No Show | Integration | Must | PASSING | Spec 11 AC-1 to AC-6. `StayChangeTests` (also refused for a guest in house and after check-out); browser: `desk-changes*.spec.ts` |
| TC-024-02 | 24 | Extension is refused when an added night is full or the assigned room has another reservation | Integration | Must | PASSING | Spec 11 AC-16, AC-17. `ExtendStayTests`: also a blocked room, and nothing is saved; browser: `desk-extend-email.spec.ts`, `desk-extend-edges.spec.ts` |
| TC-024-03 | 24 | Early checkout recalculates nights stayed (minimum 1) and refunds an overpayment automatically | Integration | Must | PASSING | Spec 07 AC-18, AC-19. CheckOutTests: from the stored rates and taxes; the newest payment is refunded first, card money to the card by itself and desk money by hand |
| TC-024-04 | 24 | Shortening a stay recalculates the total and refunds the difference | Integration | Must | PASSING | Spec 11 AC-9. `StayChangeTests`: the newest money is refunded first, and later changes do not refund the same money again |
| TC-024-05 | 24 | An underpayment after a change becomes a balance; a down payment guest pays only the difference | Integration | Must | PASSING | Spec 11 AC-9, AC-37, AC-38. `StayChangeTests`; for an extension `ExtendStayTests`, charges on the bill included; a refund that waits at the desk pays for the grown bill first (also `ChargeCheckOutTests`); browser: `desk-refund-kept.spec.ts` |
| TC-024-06 | 24 | A date change that makes the assigned room unavailable releases the room and returns the booking to Pending | Integration | Must | PASSING | Spec 11 AC-8. `StayChangeTests`: the room is taken, blocked or out of use; a free room is kept. Refused until staff saw that the room is lost (AC-34); browser: `desk-changes-seen.spec.ts` |
| TC-024-07 | 24 | After an early checkout `/manage` shows the guest the refund until it is done | E2E | Must | PASSING | Spec 07 AC-13. `manage-pages.spec.ts` |
| TC-024-08 | 24 | A change of an outdated booking is refused: other dates or guests, or another email address, than staff saw. Of two desks at the same moment one succeeds | Concurrency | Must | PASSING | Spec 11 AC-33, AC-35. `StayChangeTests`, `CorrectEmailTests`; browser: `desk-changes-seen.spec.ts`, `desk-email-seen.spec.ts` |
| TC-024-09 | 24 | An added night pays the booked amount of a nightly tax that was replaced since, once, and nothing when no rule replaced it | Unit | Must | PASSING | Spec 11 AC-40. `PriceCalculatorTests`; against the database `StayChangeTests`, `ExtendStayTests` |
| TC-025-01 | 25 | Receptionist's 1st and 2nd date change succeed; the 3rd is refused | Integration | Must | PASSING | Spec 11 AC-7. `StayChangeTests`; a change of guests alone does not count; browser: `desk-changes-limits.spec.ts` |
| TC-025-02 | 25 | Supervisor allows a 3rd change with a reason; without a reason it is refused | Integration | Must | PASSING | Spec 11 AC-7. `StayChangeTests`: the audit entry holds `override: true` and the reason. Below the limit a Modify to a later check-in date needs a reason too (AC-36) |
| TC-025-03 | 25 | Every date change is logged, recalculates the price and resets the no-show timer | Integration | Must | PASSING | Spec 11 AC-2, AC-8, AC-11. `StayChangeTests` |
| TC-025-04 | 25 | Reschedule with an empty check-out keeps the same number of nights | Unit | Must | PASSING | Spec 11 AC-3. `StayChangeTests`, against the database |
| TC-026-01 | 26 | Staff cancellation refunds everything automatically; no endpoint deletes a reservation | Integration | Must | PASSING | Spec 06 AC-20, AC-22 to AC-24. DeskActionTests: everything held is refunded for a Pending and an Approved booking, only card refunds go to Stripe, an open card payment is closed first, and no booking endpoint has a DELETE. Stripe is replaced |
| TC-026-02 | 26 | A Pending reservation whose check-in date has ended is cancelled (reason: Pending expired), nights released, payments refunded | Integration | Must | PASSING | Spec 06 AC-26, AC-27. OverdueBookingTests, unpaid and with a down payment. The night that has passed stays claimed; the rest are released. Job runs every 15 minutes |
| TC-026-03 | 26 | A failed card refund can be sent again: a new waiting refund with the same amount, reason and payment, which the refund job sends; the failed row stays unchanged. If Stripe has the first one after all, nothing new is made | Integration | Must | PASSING | Spec 06 AC-38, all four roles, own branch only. RepeatRefundTests. Stripe is replaced |
| TC-026-04 | 26 | Each failed refund is repeated once, also with two requests at the same moment; a refund that has not failed, or whose payment is disputed or charged back, gets 409 | Concurrency | Must | PASSING | Spec 06 AC-39. A failed repeat can be repeated. RepeatRefundTests |
| TC-026-05 | 26 | Staff cancel from the list and the details; the message states the amount really refunded. "Refund again" shows only next to a failed card refund that was not repeated, then the new refund's status | E2E | Must | PASSING | Spec 06 AC-34, AC-40. `desk-actions.spec.ts`, `desk-pages.spec.ts` |
| TC-027-01 | 27 | Assigning a matching room sets the room Reserved and the reservation Approved | Integration | Must | PASSING | Spec 06 AC-15 (DeskActionTests) and Spec 07 AC-26 (RoomBoardTests): the room shows as Reserved for the nights of the booking. The status is worked out, not stored |
| TC-027-02 | 27 | Assigning a room with overlapping dates is refused | Integration | Must | PASSING | Spec 06 AC-14, AC-16. DeskActionTests: 409 `ROOM_TAKEN` on any shared night; stays back to back are allowed |
| TC-027-03 | 27 | A room of a different room type is refused | Integration | Must | PASSING | Spec 06 AC-16. DeskActionTests: 409 `ROOM_NOT_ASSIGNABLE`, also for a room of another branch, a retired or blocked room and a closed building |
| TC-027-04 | 27 | A room can be assigned before any payment is made | Integration | Should | PASSING | Spec 06 AC-15. DeskActionTests |
| TC-027-06 | 27 | Releasing a room needs a reason and puts the booking back to Pending; the nights and the money stay, `ROOM_RELEASED` is audited, and assigning again for the same dates sends no second approval email | Integration | Must | PASSING | Spec 06 AC-19. DeskActionTests |
| TC-027-07 | 27 | Release is refused once the check-in date has ended in the branch, and for a booking that is not Approved or is checked in | Integration | Must | PASSING | Spec 06 AC-19 (owner, 2026-12-27). DeskActionTests: allowed at 23:59 of the date, 409 `CHECK_IN_DATE_PASSED` at 00:00 |
| TC-027-08 | 27 | Staff assign and release a room from the list and the details; when a colleague was faster, the dialog says what changed and shows the rooms or the booking as they are now | E2E | Must | PASSING | Spec 06 AC-34, AC-35. `desk-actions.spec.ts` |
| TC-034-01 | 34 | Manual No Show is allowed on or after the check-in date and refused before it | Integration | Must | PASSING | Spec 06 AC-21. DeskActionTests: refused one second before the date starts in the branch (409 `NO_SHOW_TOO_EARLY`), allowed from that moment and after the date has ended |
| TC-034-02 | 34 | Manual No Show refunds everything automatically | Integration | Must | PASSING | Spec 06 AC-21, AC-22. DeskActionTests: everything held is refunded; only card refunds go to Stripe. Stripe is replaced |
| TC-034-07 | 34 | No Show is off before the check-in date and says why; the date is that of the booking's branch, not of the browser | E2E | Must | PASSING | Spec 06 AC-36. `desk-actions.spec.ts` |
| TC-034-08 | 34 | With Stripe silent, overdue bookings are closed a few at a time, each once, and the others do not wait for one | Concurrency | Must | PASSING | Spec 08 AC-19. OverdueBookingTests |
| TC-034-09 | 34 | `/manage` shows the guest of a No Show the refund until it is done | E2E | Must | PASSING | `manage-pages.spec.ts` |

## Staff: Check-in, Check-out and Rooms

Scope items: 29, 30, 31, 35, 36, 37

| ID | Scope | Case | Type | Priority | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TC-029-01 | 29 | Check-in sets the room Occupied; the ID verified step has already recorded the document type | Integration | Must | PASSING | Spec 07 AC-2, AC-5. CheckInTests; RoomBoardTests for Occupied |
| TC-029-02 | 29 | Check-in is refused while the room is Cleaning | Integration | Must | PASSING | Spec 07 AC-4. CheckInTests: 409 `ROOM_CLEANING` until the time is over, also before the job has run |
| TC-029-03 | 29 | ID document type list matches the agreed list | Unit | Should | PASSING | Passport, Driver's license, National ID, Other. CheckInTests refuses any other value, EnumCheckConstraintTests compares the enum with the database; integration tests, not a unit test |
| TC-029-04 | 29 | Check-in is refused until the ID verified step is done; the step records who verified and when | Integration | Must | PASSING | Database CHECK as well as the service rule. Spec 07 AC-2. CheckInTests: 409 `ID_NOT_VERIFIED` |
| TC-029-05 | 29 | Undo check-in needs a reason, works until the check-in date ends in the branch, and clears the ID check | Integration | Must | PASSING | Spec 07 AC-6. CheckInTests |
| TC-029-06 | 29 | Staff verify the ID, check in and undo from the lists and the details; each refusal says why | E2E | Must | PASSING | Spec 07 AC-2 to AC-7. `desk-check-in.spec.ts` |
| TC-030-01 | 30 | Check-out sets the room Cleaning, then Available after the cleaning time | Integration | Must | PASSING | Controllable clock; job runs every minute. Spec 07 AC-20, AC-21. CheckOutTests, RoomCleaningTests |
| TC-030-02 | 30 | Cleaning time 0 skips the Cleaning state | Unit | Should | PASSING | Spec 07 AC-20. CheckOutTests, RoomCleaningTests, RoomTransferTests (integration) |
| TC-030-03 | 30 | Check-out with a balance owed is refused unless the guest chose pay after checkout | Integration | Must | PASSING | Spec 07 AC-15. CheckOutTests: 409 `BALANCE_OWED` |
| TC-030-04 | 30 | A pay-after-checkout guest who leaves owing money gets an outstanding balance under their email | Integration | Must | PASSING | Spec 07 AC-16. CheckOutDebtTests |
| TC-030-05 | 30 | The check-out is refused when any amount shown has changed; two check-outs at once give one, and the nights are given back once | Concurrency | Must | PASSING | Spec 07 AC-14, AC-20. CheckOutTests, CheckOutDebtTests |
| TC-030-06 | 30 | The check-out dialog shows the new total, the amount due and both kinds of refund, and leads to the payment when money is owed | E2E | Must | PASSING | Spec 07 AC-28. `desk-check-out.spec.ts` |
| TC-031-01 | 31 | Transfer to another room of the same room type succeeds | Integration | Must | PASSING | Spec 07 AC-22, AC-23. RoomTransferTests: the old room goes into cleaning, price and nights stay |
| TC-031-02 | 31 | Two guests moved into one room at once give one success; a room taken, in cleaning, blocked or of another type is refused | Concurrency | Must | PASSING | Spec 07 AC-22, AC-24. RoomTransferTests |
| TC-031-03 | 31 | Staff move a guest from the row menu with a room and a reason, by keyboard | E2E | Must | PASSING | Spec 07 AC-22, AC-23, AC-29. `desk-transfer.spec.ts` |
| TC-035-01 | 35 | Room status precedence is Unavailable, Occupied, Cleaning, Reserved, Available | Unit | Must | PASSING | Spec 07 AC-26. RoomBoardTests (integration) |
| TC-035-02 | 35 | Room board shows the right status for past, today and future dates | Integration | Should | NOT WRITTEN | Partly. Today and later dates pass (Spec 07 AC-26, RoomBoardTests). Past dates are refused by the owner's decision: a booking keeps only its current room (Spec 07 decision 6) |
| TC-035-03 | 35 | The board and the calendar say each status in words, filter, count, and work by keyboard | E2E | Must | PASSING | Spec 07 AC-26, AC-27, AC-29. `desk-board.spec.ts` |
| TC-036-01 | 36 | Arrivals, departures and in-house lists are correct for today in branch time | Integration | Should | PASSING | Spec 07 AC-25. StaffReservationTests: also overdue guests, and the change at midnight in the branch |
| TC-037-01 | 37 | Notifications are visible only to staff of that branch | Integration | Should | PASSING | Spec 06 AC-8 to AC-13: each person lists only their own notices, and another person's gets 404. Pending, suspended and deactivated staff and other branches receive none; Super Admins receive problems only. StaffNotificationTests for reading; recipients in StripeWebhookTests, CancelBookingTests, RefundJobTests and EmailOutboxTests |
| TC-037-02 | 37 | The bell shows the unread count, a notice opens its booking, and one or all can be marked as read; a notice without a booking is plain text | E2E | Must | PASSING | Spec 06 AC-33. `desk-pages.spec.ts`; every notice type has its own text |
| TC-037-03 | 37 | A notice with a target is a link: a booking, or the Stripe payment for Super Admins only; other addresses are not followed | E2E | Must | PASSING | Spec 08 AC-21, AC-25. NoticeTargetUrlTests, StaffNotificationTests; `desk-follow-ups.spec.ts` |

## Staff: Payments, Charges and Invoices

Scope items: 28, 32, 33

| ID | Scope | Case | Type | Priority | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TC-028-01 | 28 | Cash payment is recorded and shows settled at once | Integration | Must | PASSING | Spec 07 AC-8. DeskPaymentTests: only after check-in, up to the balance |
| TC-028-02 | 28 | Bank transfer requires a receipt photo and a reference | Integration | Must | PASSING | Spec 09 AC-11, AC-13, AC-26. `BankTransferTests`, `TransferEdgeTests` |
| TC-028-03 | 28 | External card payment requires a reference; card data is not accepted | Integration | Must | PASSING | Spec 07 AC-8. DeskPaymentTests: 400 without the reference. The request has no field for card data |
| TC-028-04 | 28 | Receipts accept JPG, PNG and PDF up to 5 MB; other types and renamed files are rejected | Integration | Must | PASSING | Spec 09 AC-12. `BankTransferTests`, `TransferEdgeTests`; the page keeps files under 2 MB, `desk-receipt.spec.ts`. The real file type is checked |
| TC-028-05 | 28 | Receipt is private; database holds only the public id; link is short-lived | Integration | Should | PASSING | Spec 09 AC-14. `BankTransferTests`, `CloudinaryClientGatewayTests`; also tried with the real Cloudinary account |
| TC-028-06 | 28 | Staff can record a Pending refund for cash, transfer or external card payments | Integration | Must | PASSING | Spec 07 AC-11, Spec 09 AC-15. `DeskPaymentTests`, `BankTransferTests` |
| TC-028-07 | 28 | A failed card refund is recorded once as returned by cash or bank transfer; refused when Stripe already returned money or the payment is disputed, and nothing is saved when Stripe does not answer | Concurrency | Must | PASSING | Spec 08 AC-1 to AC-6, AC-33. RecordRefundTests, RepeatRefundTests; also tried by hand with Stripe test cards |
| TC-028-08 | 28 | The desk offers "Refund again" or "Record refund" as the server says, asks for the reference of a transfer, and explains each refusal | E2E | Must | PASSING | Spec 08 AC-26, AC-33. `desk-follow-ups.spec.ts`; also tried by hand |
| TC-028-09 | 28 | Two desk payments at once never exceed the balance; the same payment sent twice is saved once | Concurrency | Must | PASSING | Spec 07 AC-9. DeskPaymentTests |
| TC-028-10 | 28 | Before a desk payment or a check-out the guest's open online payment is closed at Stripe; when Stripe does not answer nothing is saved | Concurrency | Must | PASSING | Spec 07 AC-10. DeskPaymentTests, CheckOutDebtTests. Stripe is replaced |
| TC-028-11 | 28 | Staff record cash or a terminal card and returned refunds; after a lost answer the same payment keeps its key, also when the dialog was closed in between | E2E | Must | PASSING | Spec 07 AC-28, AC-29. `desk-payments.spec.ts` |
| TC-028-12 | 28 | A Supervisor or higher corrects a wrong desk payment or refund record with a reason, never their own; the balance and the debt follow, and two corrections at once save one | Concurrency | Must | PASSING | Spec 09 AC-17 to AC-19, AC-28, Spec 11 AC-41 (a corrected refund pays what the guest owes first). `CorrectionTests`, `PaymentCorrectionEdgeTests`, `RefundCorrectionEdgeTests`; `desk-corrections.spec.ts` |
| TC-028-13 | 28 | A transfer above the balance is saved with the rest as a waiting refund, after staff confirmed that amount | Integration | Must | PASSING | Spec 09 AC-25. `BankTransferTests`, `TransferEdgeTests`; `desk-record-payment.spec.ts` |
| TC-028-14 | 28 | After check-out only the part of a failed card refund that is still due is recorded, and only with the amount staff confirmed | Integration | Must | PASSING | Spec 09 AC-29. `RefundCorrectionEdgeTests`; `desk-money.spec.ts`; also tried with a refund that failed at Stripe |
| TC-028-15 | 28 | The check-out, cancel and no-show dialogs name a refund that already waits at the desk, `/manage` shows it before check-out too, and the emails that close a booking count it | E2E | Should | PASSING | Spec 09 AC-30. `desk-check-out.spec.ts`, `manage-pages.spec.ts`; emails: `BankTransferTests` |
| TC-028-16 | 28 | Once Stripe itself has failed a refund of a card payment, no automatic refund goes to that card again: the desk returns and records the money, also what the failed refund does not cover; another card still gets its refund | Integration | Must | PASSING | Spec 11 AC-42. `StayChangeTests`, `ChargeCheckOutTests`, `FolioChargeTests`, `RefundCorrectionEdgeTests`. Stripe is replaced |
| TC-032-01 | 32 | Adding a charge updates the bill total and emails the guest | Integration | Must | PASSING | Spec 09 AC-2, AC-6, AC-9. `FolioChargeTests`, `ChargeRulesTests`, `BillViewsTests`, `ChargeCheckOutTests`: the guest gets one email with the whole bill at check-out, with the type of each charge and never the text of staff, and again after a later void, not one for each charge. `desk-charges.spec.ts`, `desk-bill.spec.ts`; also tried on the real pages |
| TC-032-02 | 32 | Charges and totals use whole minor units with no rounding drift | Unit | Must | PASSING | Spec 09 AC-3. `ChargeRulesTests`: every tax rounds half up on its own, yen has no decimals; `ChargeCheckOutTests`: the amounts of every bill email add up |
| TC-033-01 | 33 | Staff can issue an invoice or receipt PDF and resend the confirmation email | Integration | Should | NOT WRITTEN | Partly. The resend passes (Spec 10 AC-11 to AC-14: `ResendConfirmationTests`): every role and branch, a new link in every status while earlier links still work, one waiting email at most, the three refusals, and the audit entry. The button (AC-18) passes too: `desk-new-booking.spec.ts` and `desk-new-booking-edges.spec.ts`. The PDFs are Phase 5 |

## Supervisor

Scope items: 38, 39, 40, 41, 42, 43, 44

| ID | Scope | Case | Type | Priority | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TC-038-01 | 38 | Supervisor can void or correct a charge or invoice; the entry is kept and audited with a reason | Integration | Must | NOT WRITTEN | Partly. Voiding a charge with a reason passes, also after check-out (Spec 09 AC-5: `FolioChargeTests`, `ChargeRulesTests`, `ChargeCheckOutTests`). A wrong charge is voided and added again. Missing: invoices (Scope 33) |
| TC-039-01 | 39 | Goodwill refund within the branch limit is approved | Integration | Must | PASSING | Spec 13 AC-4. `GoodwillRequestTests` |
| TC-039-02 | 39 | Goodwill refund above the limit is refused and goes to a Manager | Integration | Must | PASSING | Spec 13 AC-4. `GoodwillRequestTests` |
| TC-039-03 | 39 | The employee who requested a goodwill refund cannot approve or reject it | Integration | Must | PASSING | Spec 13 AC-5. `GoodwillRequestTests`, and the database CHECK in `BookingEntityMappingTests` |
| TC-039-04 | 39 | Of twenty requests, or twenty decisions, at the same moment, one succeeds and the money goes back once | Integration | Must | PASSING | `GoodwillEdgeTests` (AC-3, AC-13) |
| TC-039-05 | 39 | An approval at the same moment as a charge, a check-out or a payment correction: paid minus returned minus kept adds up | Integration | Must | PASSING | `GoodwillEdgeTests` (AC-9) |
| TC-039-06 | 39 | An approval that fails halfway saves nothing and can be approved again | Integration | Must | PASSING | `GoodwillEdgeTests` (AC-7) |
| TC-039-07 | 39 | After a goodwill refund, a longer stay, a shorter stay and an early check-out charge and return the right amounts | Integration | Must | PASSING | `GoodwillMoneyTests` (AC-9, AC-16) |
| TC-039-08 | 39 | After a lost answer a goodwill request, a decision or a recorded refund is not sent again before a fresh read, also not with Enter | E2E | Must | PASSING | Spec 13 AC-32. `desk-approvals.spec.ts`, `desk-follow-ups.spec.ts` |
| TC-039-09 | 39 | Supervisor, Manager and Super Admin each have one Approvals page; a button that cannot work is off and says why | E2E | Must | PASSING | Spec 13 AC-28, AC-29. `desk-approvals.spec.ts` |
| TC-039-10 | 39 | While a booking is open, the guest page tells what a failed card refund still owes, until it is sent again or recorded | Integration, E2E | Must | PASSING | Spec 13 AC-36. `GoodwillMoneyTests`, `manage-bill.spec.ts` |
| TC-040-01 | 40 | Room transfer to a different room type is approved with the price adjusted by the money formula | Integration | Must | PASSING | Spec 13 AC-22, AC-23. `RoomTypeChangeTests`, `RoomTypeChangeEdgeTests` |
| TC-040-02 | 40 | The employee who requested a room-type change cannot decide it | Integration | Must | PASSING | Spec 13 AC-5. `RoomTypeChangeTests` |
| TC-040-03 | 40 | Two approvals for the last night of a type, or for one room: one succeeds and the other keeps its room, price and nights | Integration | Must | PASSING | Spec 13 AC-24. `RoomTypeChangeTests`, `RoomTypeChangeEdgeTests` |
| TC-040-04 | 40 | Two guests who swap room types at the same moment: no server error, nothing oversold | Integration | Must | PASSING | Spec 13 AC-24. `RoomTypeChangeTests` |
| TC-040-05 | 40 | Of twenty approvals of one room-type change, one succeeds, the others are told that the request changed, and the money goes back once | Integration | Must | PASSING | Spec 13 AC-13. `RoomTypeChangeEdgeTests` |
| TC-040-06 | 40 | A room-type change with goodwill, with a refund waiting at the desk and with a failed card refund returns and keeps the right amounts | Integration | Must | PASSING | Spec 13 AC-23. `RoomTypeChangeEdgeTests` |
| TC-040-07 | 40 | "Change room type" shows the types and their free rooms, then the new total, the difference and the refund or balance before sending, and says that the room is not held | E2E | Must | PASSING | Spec 13 AC-33. `desk-room-type.spec.ts` |
| TC-040-08 | 40 | "Change room type" sends nothing without a type, a room, its amounts and a reason; another room asks for its own amounts; it is off with a reason when the booking cannot change | E2E | Must | PASSING | Spec 13 AC-33. `desk-room-type.spec.ts` |
| TC-040-09 | 40 | Every error of a room-type request has its own text and keeps what was typed | E2E | Must | PASSING | Spec 13 AC-32. `desk-room-type.spec.ts` |
| TC-040-10 | 40 | A double click or Enter sends one room-type request, and after a lost answer nothing is sent before the booking is read again | E2E | Must | PASSING | Spec 13 AC-32, AC-33. `desk-room-type.spec.ts` |
| TC-040-11 | 40 | Approving a room-type change shows the live price, says that the guest moves at once, and sends the amounts on show once | E2E | Must | PASSING | Spec 13 AC-34. `desk-approve-room-type.spec.ts` |
| TC-040-12 | 40 | After `AMOUNTS_CHANGED` the approve dialog shows the new amounts and asks again; the new press sends them | E2E | Must | PASSING | Spec 13 AC-34. `desk-approve-room-type.spec.ts` |
| TC-040-13 | 40 | A room-type change with a `problem` says why, cannot be approved and can still be rejected | E2E | Must | PASSING | Spec 13 AC-29, AC-32. `desk-approve-room-type.spec.ts` |
| TC-040-14 | 40 | After a lost answer the price is read again before Approve is offered, and a late answer does not close the dialog of another request | E2E | Must | PASSING | Spec 13 AC-32. `desk-approve-room-type.spec.ts` |
| TC-040-15 | 40 | A refund that waits at the desk is told when asking for and approving a dearer room, which uses it | E2E | Must | PASSING | Spec 13 AC-33, AC-34. `desk-room-type.spec.ts`, `desk-approve-room-type.spec.ts` |
| TC-040-16 | 40 | At 320 by 568, 320 by 640 and 375 by 667 the booking and all its buttons can be reached | E2E | Should | PASSING | Spec 13 AC-33. `desk-room-type.spec.ts` |
| TC-042-01 | 42 | Blocking a room shows it as Unavailable | Integration | Must | NOT WRITTEN |  |
| TC-042-02 | 42 | Block is refused when an approved reservation holds the room | Integration | Must | NOT WRITTEN |  |
| TC-042-03 | 42 | Block is refused when it would cause overbooking of the room type | Integration | Must | NOT WRITTEN |  |
| TC-042-04 | 42 | Releasing a block makes the room available again | Integration | Should | NOT WRITTEN |  |
| TC-043-01 | 43 | Daily summary shows correct occupancy, arrivals, departures and revenue | Integration | Should | NOT WRITTEN |  |
| TC-044-01 | 44 | Supervisor can read the audit trail of own branch only and cannot change it | Integration | Must | NOT WRITTEN |  |

## Branch Manager

Scope items: 45, 47, 48, 49, 50, 51, 52, 53, 54

| ID | Scope | Case | Type | Priority | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TC-045-01 | 45 | Manager can approve a refund of any amount | Integration | Must | PASSING | Spec 13 AC-4. `GoodwillRequestTests` |
| TC-047-01 | 47 | Manager can manage buildings, rooms and room types of own branch only | Integration | Should | NOT WRITTEN |  |
| TC-047-02 | 47 | Changing a room type price does not change existing reservations | Integration | Must | NOT WRITTEN |  |
| TC-047-03 | 47 | Room photo upload works and shows on the guest pages | Manual | Should | MANUAL-PENDING |  |
| TC-048-01 | 48 | Branch settings (max stay, max advance booking, down payment %, pay after checkout, refund limit, cleaning time) are saved and applied | Integration | Must | NOT WRITTEN |  |
| TC-048-02 | 48 | Changing tax rules does not change existing reservations | Integration | Must | NOT WRITTEN |  |
| TC-048-03 | 48 | Down payment percentage below 30% is refused | Unit | Must | NOT WRITTEN |  |
| TC-049-01 | 49 | Manager writes off an own-branch outstanding balance with a reason; booking block is lifted | Integration | Must | PASSING | Spec 14 AC-4. `DebtTests` |
| TC-049-02 | 49 | A Manager of another branch cannot write off the balance | Integration | Must | PASSING | Spec 14 AC-4: 404, nothing changes. `DebtTests` |
| TC-050-01 | 50 | Dashboard figures (revenue, occupancy, ADR, cancellations, no-shows, ratings, outstanding balances) match the data | Integration | Should | NOT WRITTEN |  |
| TC-050-02 | 50 | Dashboard PDF export downloads | Integration | Should | NOT WRITTEN |  |
| TC-051-01 | 51 | Full audit trail of own branch is visible; other branches are not | Integration | Must | NOT WRITTEN |  |
| TC-052-01 | 52 | Disputes exist only for Stripe card payments; the dispute webhook updates the payment | Integration | Should | PASSING | Spec 14 AC-11, AC-18. `DisputeTests`, `DisputeEventEdgeTests`: repeated, parallel and late events |
| TC-052-02 | 52 | Disputed money counts as paid but never goes back; when the dispute ends, each amount goes back once with one email to the guest | Concurrency | Must | PASSING | Spec 14 AC-12 to AC-14, AC-17. `DisputeTests`, `DisputeEventEdgeTests`, `DisputeMoneyEdgeTests` |
| TC-052-03 | 52 | A dispute lost after check-out opens, changes or reopens the debt and blocks the email; before check-out, cancelled or no-show makes none; a later win settles it | Integration | Must | PASSING | Spec 14 AC-15, AC-16, AC-19. `DisputeTests`, `DisputeMoneyEdgeTests` |
| TC-052-04 | 52 | A Manager lists the disputes of their own branch, a Super Admin those of any branch, others get 403; a dispute without a booking is told to the Super Admins once | Integration | Must | PASSING | Spec 14 AC-20, AC-21. `DisputeTests`, `DisputeViewEdgeTests` |
| TC-052-05 | 49, 52, 64 | Staff pages: a Manager and a Super Admin see real debts and disputes by status and write a debt off with a reason and a confirmation; a Supervisor or higher checks out an unpaid guest with a reason, a Receptionist cannot; a booking shows what a dispute took | E2E | Must | PASSING | Spec 14 AC-22 to AC-24, mocked API. `manager-debts`, `manager-debts-lists`, `manager-write-off-edges`, `desk-unpaid-check-out` |
| TC-052-06 | 49, 52, 64 | Guest pages: a guest who left pays online while a debt is open, and only then; what is being refunded comes from the server, no money is told twice, and no dispute is named | E2E | Must | PASSING | Spec 14 AC-25, mocked API. `manage-debt-view`, `manage-debt-payment`, `manage-pages`, `manage-payment-pages`, `manage-bill`; server side `GuestRefundViewTests`, `DisputeTests`, `DisputeMoneyEdgeTests` |
| TC-052-07 | 49, 52, 64 | In the running app with Stripe test cards: an unpaid guest checks out, pays from the email or is written off; a dispute is won and refunded once, another is lost after check-out and the guest pays the debt | Manual | Must | PASSING | Spec 14 AC-26. Run by hand on 2027-01-02, also with a partly lost payment and an inquiry |
| TC-053-01 | 53 | Alerts appear for low availability, unpaid balances left, and refunds waiting to be recorded | Integration | Should | NOT WRITTEN |  |
| TC-054-01 | 54 | Hiding a review needs a reason; hidden reviews are not shown or counted and the action is audited | Integration | Could | NOT WRITTEN |  |

## Super Admin

Scope items: 55, 56, 58, 59, 60, 61, 62

| ID | Scope | Case | Type | Priority | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TC-055-01 | 55 | Super Admin can create, edit, activate and deactivate branches with country, timezone and currency | Integration | Must | NOT WRITTEN |  |
| TC-055-02 | 55 | Closing a branch cancels its future reservations and refunds everything paid | Integration | Must | NOT WRITTEN |  |
| TC-055-03 | 55 | Closing a branch is refused while guests are checked in | Integration | Must | NOT WRITTEN |  |
| TC-055-04 | 55 | Closing a branch while a person is moved into it (or invited to it) at the same moment: both lock the branch row, the move checks after the lock that the branch is still open, and nobody ends up in a closed branch | Concurrency | Must | NOT WRITTEN | Acceptance criterion of closing a branch (owner, 2026-12-31). Written with that feature |
| TC-056-01 | 56 | Global defaults apply to new branches | Integration | Should | NOT WRITTEN |  |
| TC-058-01 | 58 | Master lists of themes and amenities and their translations can be managed | Integration | Should | NOT WRITTEN |  |
| TC-059-01 | 59 | New legal versions can be published; new bookings record the new version, old acceptances keep theirs | Integration | Should | NOT WRITTEN |  |
| TC-060-01 | 60 | Anonymization replaces name, email and phone on reservations | Integration | Should | NOT WRITTEN |  |
| TC-060-02 | 60 | Anonymization is rejected while the email has an open outstanding balance | Integration | Should | NOT WRITTEN |  |
| TC-061-01 | 61 | Company dashboards and branch comparisons match the data | Integration | Should | NOT WRITTEN |  |
| TC-062-01 | 62 | Company-wide audit trail is visible to Super Admin only | Integration | Should | NOT WRITTEN |  |

## Critical Scenarios (S13, all must pass)

Scope items: 8, 14, 22, 27, 34, 49

| ID | Scope | Case | Type | Priority | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TC-008-09 | 8 | Double booking: 50 guests book the last room of a type at once; exactly one succeeds and the others are refunded | Concurrency | Must | PASSING | Spec 03 AC-28: 50 paid events at once on Testcontainers, 1 booking and 49 waiting refunds. StripeWebhookTests. The k6 run waits for staging |
| TC-008-10 | 8 | The same Stripe event delivered twice creates one reservation | Integration | Must | PASSING | Spec 03 AC-17, in a row and at the same moment. StripeWebhookTests |
| TC-008-11 | 8 | Payment succeeds but the room is gone: automatic refund and a message to the guest | Integration | Must | PASSING | Spec 03 AC-27, AC-35: sold out, a stay rule, a closed branch or an inactive room type. StripeWebhookTests; the page in `manage-pages.spec.ts`. Stripe is replaced; also checked by hand with real Stripe on 2026-12-25 |
| TC-008-12 | 8 | Payment succeeds but the checkout intent is missing: automatic refund | Integration | Must | PASSING | Spec 03 AC-33, AC-34, also for another payment id, amount or currency. StripeWebhookTests. Stripe is replaced; the missing intent was also checked by hand with real Stripe on 2026-12-25 |
| TC-008-13 | 8 | Webhook with an invalid signature is rejected | Integration | Must | PASSING | Spec 03 AC-15. StripeWebhookTests |
| TC-014-05 | 14 | Refund never exceeds the amount paid across all payments | Integration | Must | PASSING | Spec 04 AC-5: only what is still held of each payment is refunded. CancelBookingTests |
| TC-022-04 | 22 | A stayed guest who leaves owing money blocks new bookings by that email at every branch; a no-show does not | Integration | Must | PASSING | Spec 07 AC-16, AC-17. CheckOutDebtTests: the debt is saved under the email, the rule every checkout asks refuses that email, and paying the debt opens it again. CheckoutIntentTests: the checkout answers 409 `OUTSTANDING_BALANCE`. CheckInTests: a no-show leaves no debt |
| TC-027-05 | 27 | Two receptionists assign the same room to overlapping reservations at once; exactly one succeeds | Concurrency | Must | PASSING | Spec 06 AC-17. DeskActionTests: 60 rounds give one 200 and one 409, never a 500. A lock on the room decides, and the exclusion constraint behind it is tested alone |
| TC-034-03 | 34 | No-show job: an Approved reservation past the cutoff becomes No Show, frees the room and creates a full refund | Integration | Must | PASSING | Spec 06 AC-25, AC-27. OverdueBookingTests: the remaining nights are freed and everything held is refunded; cash, transfer and external card get a Pending refund. A No Show holds no room: DeskActionTests (AC-14). Stripe is replaced |
| TC-034-04 | 34 | No-show cutoff is 24:00 of the check-in date in the branch timezone: 23:59 is not a no-show, 00:00 is | Integration | Must | PASSING | Spec 06 AC-25. OverdueBookingTests with MutableClock: nothing changes at 23:59:59, and it is a no-show at 00:00, in eight cases from UTC+14 to UTC-11 and across clock changes. The cutoff itself: DeskActionTests (AC-15) |
| TC-034-05 | 34 | Unpaid and pay-after-checkout no-shows owe nothing | Integration | Must | PASSING | `DeskActionTests` (by staff) and `OverdueBookingTests` (by the job): a balance of 0 and no outstanding balance row |
| TC-034-06 | 34 | Each background job runs on one instance only | Integration | Should | NOT WRITTEN | Partly. Each of the six jobs takes its own ShedLock lock (CheckoutIntentCleanupJobTests, EmailOutboxJobTests, InventoryJobTests). Two runs of the overdue job at once, without ShedLock, close each booking once (Spec 06 AC-28, OverdueBookingTests). Missing: two app instances at the same time |
| TC-049-03 | 49 | Optimistic locking: two staff editing the same reservation at once; the second gets a conflict | Concurrency | Should | NOT WRITTEN |  |
| TC-008-14 | 8 | Stripe down: no new card bookings, but pay after checkout and staff bookings still work | Integration | Should | PASSING | The guest part: Spec 03 AC-10 (CardCheckoutIntentTests, CardCheckoutIntentCommitTests). Staff bookings: Spec 10 AC-2, StaffBookingTests (a staff booking never calls Stripe) |
| TC-008-15 | 8 | Redis down: caches skipped, rate limits fall back to local, booking still works | Integration | Should | NOT WRITTEN |  |

## Access and Security

Scope items: 21, 12, 62

| ID | Scope | Case | Type | Priority | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TC-021-10 | 21 | Role matrix: every endpoint run as every role and branch matches the scope in S02 | Integration | Must | NOT WRITTEN | Generated test. Partly: the desk endpoints are checked signed out and as all four roles, reading in `StaffReservationTests` and `StaffNotificationTests` (Spec 06 AC-1), the actions in `DeskActionTests` and `RepeatRefundTests`. Missing: every other endpoint |
| TC-021-11 | 21 | A staff member can never read or change another branch's data, including by guessing ids | Integration | Must | NOT WRITTEN | Partly: another branch's booking is 404 and nothing changes, for reading (`StaffReservationTests`, Spec 06 AC-2) and for every desk action (`DeskActionTests`, `RepeatRefundTests`); another person's notice is 404 (`StaffNotificationTests`). Missing: the staff endpoints of later phases |
| TC-012-05 | 12 | No endpoint exposes another guest's booking by reservation number or id | Integration | Must | PASSING | Spec 02 AC-40 and Spec 04 AC-10, for the endpoints that exist in 1d, cancel and balance payment included. Extend it when a new endpoint returns booking data. ManageBookingTests, CancelBookingTests, BalancePaymentTests |
| TC-021-12 | 21 | API responses use DTOs; no password hashes, token hashes or internal fields appear | Integration | Must | NOT WRITTEN | Sign-in response checked in `AuthFlowTests`; needs the other endpoints |
| TC-021-13 | 21 | Errors use the RFC 7807 shape with a code and request id; no stack traces | Integration | Must | PASSING | `BackendBaseTests`, `ErrorDispatchTests`, `StructuredLoggingTests` |
| TC-021-14 | 21 | Security headers are present: CSP, HSTS, no sniffing, Referrer-Policy no-referrer | Integration | Must | PASSING | `BackendBaseTests` |
| TC-021-15 | 21 | CORS allows known origins only | Integration | Must | PASSING | `BackendBaseTests` |
| TC-062-02 | 62 | Audit log rows cannot be updated or deleted, even directly in the database | Integration | Must | NOT WRITTEN |  |
| TC-062-03 | 62 | Reservations and payments cannot be deleted at the database level | Integration | Must | NOT WRITTEN |  |
| TC-021-16 | 21 | Logs contain no password, token or full card data; emails are masked where possible | Integration | Must | NOT WRITTEN | Partly: password and link token in the set-password flow checked by `PasswordFlowTests`; card data and email masking not yet |
| TC-021-17 | 21 | PostHog does not load until consent and never loads on /manage or /history | E2E | Should | NOT WRITTEN |  |
| TC-021-18 | 21 | Guest pages pass accessibility checks (WCAG 2.1 AA) | E2E | Should | NOT WRITTEN |  |
| TC-021-19 | 21 | Dependency scan passes in CI (Dependabot, npm audit, OWASP Dependency-Check) | Manual | Should | MANUAL-PENDING | CI job |
| TC-021-20 | 21 | API docs open without sign-in only where springdoc is enabled (dev); otherwise they need sign-in | Integration | Should | PASSING | `BackendBaseTests`, `ApiDocsDisabledTests` |

## Not Allowed (S02 cannot list)

Each case proves the action is refused. The role matrix test covers these too, but separate cases give readable failures.

| ID | Scope | Case | Type | Priority | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TC-X13-01 | not-allowed 13 | No Expired status exists; a reservation is created only after payment succeeds or the email code is accepted | Integration | Must | NOT WRITTEN | |
| TC-X16-01 | not-allowed 16 | A guest cannot sign in to the staff portal | Integration | Must | PASSING | `AuthFlowTests` (an email with no employee gets `INVALID_CREDENTIALS`) |
| TC-X17-01 | not-allowed 17 | A guest cannot choose a room number | Integration | Must | NOT WRITTEN | |
| TC-X19-01 | not-allowed 19 | A guest cannot change dates, guest count or extend a stay | Integration | Must | NOT WRITTEN | |
| TC-X23-01 | not-allowed 23 | A guest cannot pay by cash or bank transfer through the website | Integration | Must | NOT WRITTEN | |
| TC-X25-01 | not-allowed 25 | A Receptionist cannot approve refunds | Integration | Must | NOT WRITTEN | |
| TC-X26-01 | not-allowed 26 | A Receptionist cannot void charges or invoices | Integration | Must | NOT WRITTEN | |
| TC-X27-01 | not-allowed 27 | A Receptionist cannot change prices, tax rules, payment settings or branch policies | Integration | Must | NOT WRITTEN | |
| TC-X28-01 | not-allowed 28 | A Receptionist cannot manage employee accounts | Integration | Must | NOT WRITTEN | |
| TC-X29-01 | not-allowed 29 | A Receptionist cannot block rooms | Integration | Must | NOT WRITTEN | |
| TC-X30-01 | not-allowed 30 | A Receptionist cannot view the audit trail | Integration | Must | NOT WRITTEN | |
| TC-X31-01 | not-allowed 31 | Nobody can permanently delete reservations or payments | Integration | Must | NOT WRITTEN | |
| TC-X32-01 | not-allowed 32 | A Receptionist cannot approve a transfer to a different room type | Integration | Must | NOT WRITTEN | |
| TC-X33-01 | not-allowed 33 | A Receptionist or Supervisor cannot write off outstanding balances | Integration | Must | PASSING | Spec 14 AC-4: 403, nothing changes. `DebtTests` |
| TC-X34-01 | not-allowed 34 | A Receptionist cannot change dates of the same reservation more than 2 times | Integration | Must | PASSING | Spec 11 AC-7. `StayChangeTests`: 403 `DATE_CHANGE_LIMIT`, nothing changes |
| TC-X35-01 | not-allowed 35 | A Supervisor cannot approve refunds above the branch limit | Integration | Must | NOT WRITTEN | |
| TC-X36-01 | not-allowed 36 | A Branch Manager cannot create, edit or close branches | Integration | Must | NOT WRITTEN | |
| TC-X37-01 | not-allowed 37 | A Branch Manager cannot change global settings | Integration | Must | NOT WRITTEN | |
| TC-X38-01 | not-allowed 38 | A Branch Manager cannot manage other branches' employees or create Super Admins | Integration | Must | NOT WRITTEN | |
| TC-X39-01 | not-allowed 39 | A Branch Manager cannot manage the theme and amenity master lists | Integration | Must | NOT WRITTEN | |
| TC-X40-01 | not-allowed 40 | A Branch Manager cannot publish legal versions or handle data requests | Integration | Must | NOT WRITTEN | |
| TC-X41-01 | not-allowed 41 | Nobody can edit or delete audit log entries | Integration | Must | NOT WRITTEN | |
| TC-X43-01 | not-allowed 43 | A branch's currency cannot be changed after it has reservations | Integration | Must | NOT WRITTEN | |

## Overall Summary

| Group | Total | Not written | Manual pending | Passing | Failing |
| --- | --- | --- | --- | --- | --- |
| Guest: Search and Price | 58 | 4 | 3 | 51 | 0 |
| Guest: Booking and Payment | 99 | 2 | 0 | 97 | 0 |
| Guest: Manage, Cancel and History | 44 | 8 | 0 | 36 | 0 |
| Staff: Sign In and Accounts | 33 | 5 | 0 | 28 | 0 |
| Staff: Reservations and Changes | 39 | 0 | 0 | 39 | 0 |
| Staff: Check-in, Check-out and Rooms | 22 | 1 | 0 | 21 | 0 |
| Staff: Payments, Charges and Invoices | 19 | 1 | 0 | 18 | 0 |
| Supervisor | 12 | 12 | 0 | 0 | 0 |
| Branch Manager | 15 | 14 | 1 | 0 | 0 |
| Super Admin | 10 | 10 | 0 | 0 | 0 |
| Critical Scenarios (S13, all must pass) | 15 | 3 | 0 | 12 | 0 |
| Access and Security | 14 | 8 | 1 | 5 | 0 |
| Not Allowed (S02 cannot list) | 23 | 21 | 0 | 2 | 0 |
| **All** | **403** | **89** | **5** | **309** | **0** |

Last updated: 2026-12-31 (no second try after a card refund failed at Stripe, Spec 11 AC-42: TC-028-16 added and passing; earlier: a corrected refund pays the bill first, Spec 11 AC-41: TC-028-12 extended; backend 2011 of 2011; earlier: the owner's decisions on Phase 2e, Spec 11 AC-33 to AC-40: TC-024-08 and TC-024-09 added and passing, TC-024-05, TC-024-06 and TC-025-02 extended; backend 2006 of 2006; earlier: Phase 2e, booking changes, Spec 11: TC-024-01, 02, 04, 05 and 06, TC-025-01 to 04 and TC-X34-01 pass; earlier: the bill email prints the type of a charge: TC-032-01 extended, no case changed its status; backend 1858 of 1858; earlier: security fixes of Phase 2d: tests added to TC-022-02 and TC-033-01, no case changed its status; backend 1858 of 1858, browser 571 of 571 in the desk and staff specs with mocked calls; earlier: Phase 2d, the New reservation dialog and the resend button, Spec 10 part 3: the browser parts of TC-022-02 and TC-033-01, no case changed its status; browser 867 of 881 with mocked calls, every desk and staff spec passing; earlier: Phase 2d, resend the booking link, Spec 10 part 2: TC-033-01 partly written; backend 1857 of 1857; earlier: Phase 2d, second test round of Spec 10 part 1: StaffBookingEdgeTests added, no case changed its status; backend 1846 of 1846; earlier, 2026-12-29: Phase 2d, staff bookings, Spec 10 part 1: TC-022-02 and TC-022-03 now passing, and the staff parts of TC-009-06 and TC-008-14; backend 1826 of 1826; earlier: Phase 2c, transfers and corrections, Spec 09 parts 2, 3 and 5: TC-028-02 and TC-028-04 to TC-028-06 now passing; TC-028-12 to TC-028-15 added, passing; backend 1818 of 1818, browser 662 of 662 in the desk, manage and history specs with mocked calls; earlier: charges, Spec 09 parts 1 and 4: TC-011-02, TC-032-01 and TC-032-02 now passing, TC-038-01 partly; backend 1601 of 1601, browser 483 of 483 in the desk, manage and history specs with mocked calls; earlier, 2026-12-28: TC-011-08, TC-014-10 and TC-034-09 added, passing; TC-024-07 added, passing; earlier: Phase 2b, Spec 07: TC-022-04, TC-024-03, TC-027-01, TC-028-01, TC-028-03, TC-029-01 to TC-029-04, TC-030-01 to TC-030-04, TC-031-01, TC-035-01 and TC-036-01 now passing; TC-028-09 to TC-028-11, TC-029-05, TC-029-06, TC-030-05, TC-030-06, TC-031-02, TC-031-03 and TC-035-03 added, passing; TC-028-06 and TC-035-02 partly written; backend 1477 of 1477 in the full run and 3 tests added after it, passing; browser 442 of 442 in the specs with mocked calls, one of them after its menu order was corrected; earlier: Spec 08: TC-004-03, TC-008-22 to TC-008-24, TC-013-10, TC-013-11, TC-021-33, TC-023-09, TC-028-07, TC-028-08, TC-034-08 and TC-037-03 added, passing; TC-013-01, TC-013-03 and TC-013-08 changed for the code; backend 1206 of 1206 on all parts together, browser 354 of 354 in the ten specs with mocked calls; earlier: 2026-12-27, Phase 2a Part 6 and the end of Part 4: TC-011-06, TC-011-07, TC-023-07, TC-023-08, TC-026-05, TC-027-08 and TC-034-07 added, passing; backend 1006 of 1006, browser 114 of 114 in the desk, staff and manager specs, one of them on a second try; earlier: Phase 2a Parts 3 to 5: TC-026-01, TC-026-02, TC-027-02 to TC-027-05 and TC-034-01 to TC-034-05 now passing, and TC-020-02, which Phase 1d already proved; TC-021-32, TC-023-02 to TC-023-06, TC-026-03, TC-026-04, TC-027-06, TC-027-07 and TC-037-02 added, passing; TC-027-01 and TC-034-06 partly written; TC-034-04 is now Integration; the totals are counted again. Backend 1003 of 1003, browser 50 of 50 in the desk, staff and manager specs; earlier: Phase 2a Part 2: TC-037-01 now passing; backend 868 of 868; earlier: Phase 2a Part 1: TC-023-01 now passing; TC-021-10 and TC-021-11 partly written; backend 841 of 841; earlier: review fixes of Phase 1e: TC-013-07 to TC-013-09 added, passing; last runs 2026-12-26, backend 813 of 813, and the six booking and history specs 203, all passing in at least one of two runs, see the tracker; earlier: Phase 1e booking history; backend 807 of 807 and browser 158 of 158 in the specs that need no backend: TC-006-03, TC-013-01 and TC-013-02 now passing; TC-013-03 to TC-013-06 added, passing; TC-012-04 partly written; earlier: docs sync of Phase 1d, no new test run; last runs 2026-12-26, backend 745 of 745 and browser 120 of 120: TC-014-01 to TC-014-05 and TC-015-01 now passing; TC-014-06 to TC-014-09 and TC-015-03 to TC-015-05 added, passing; TC-012-09 changed; TC-011-02 and TC-012-04 partly written; earlier: 2026-12-25, real Stripe test-card run: TC-008-07 and TC-008-21 now passing; earlier: Phase 1c Parts 3 to 5: TC-008-16 to TC-008-21 added, 21 waits for Stripe test keys; TC-008-09, 11 and 12 now passing; TC-006-21 and TC-006-22 changed for the card options; earlier: Phase 1c Parts 1 and 2 card payment backend: TC-008-01, 02, 04, 05, 08, 10 and 13 now passing; 06, 07 and 14 partly written; earlier: Phase 1b Part 6 `/book` and the code step: TC-006-21 to TC-006-46 added, passing; earlier: Phase 1b Part 5 manage and confirmed pages: TC-012-09 to TC-012-11 added, passing; TC-012-03 now passing; TC-012-04 partly written; earlier: Phase 1b Part 4 manage view: TC-006-20 and TC-012-06 to TC-012-08 added, passing; TC-012-01, TC-012-02 and TC-012-05 now passing; TC-012-03 and TC-012-04 partly written; earlier: /test on Part 3: edge tests added to TC-006-15, TC-006-17, TC-006-18 and TC-009-05, no status change; Phase 1b Part 3 verify and hand-off: TC-006-11 to TC-006-19 added, passing; TC-007-02, TC-009-02, TC-009-05, TC-011-01 and TC-011-04 now passing; TC-009-06, TC-012-04 and TC-019-01 partly written; earlier, 2026-12-23: TC-006-10 and TC-009-12 added for the review's two test gaps, passing; Phase 1b Part 2 test pass: TC-006-04 to TC-006-09, TC-007-18 and TC-009-09 to TC-009-11 added; TC-006-01, TC-006-02, TC-007-01, TC-008-03, TC-009-01, TC-009-03, TC-009-04, TC-009-07, TC-009-08 and TC-022-01 now passing; TC-006-03, TC-008-08 and TC-009-06 partly written, rest waits for later parts; earlier, 2026-12-20: TC-007-15 to TC-007-17 added for legal text 1.0 and the table checks, passing; earlier: TC-007-14 for the legal pages with no published version, passing; Phase 1b Part 1 legal documents test pass, TC-007-03 to TC-007-13, all 11 passing, TC-007-13 checked by hand)
