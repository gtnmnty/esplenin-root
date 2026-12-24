# Verify: Booking Without a Card · spec 02 · updated 2026-12-24
_Steps derived from spec 02 acceptance criteria. `/check verify` runs these; `/test` locks the durable ones._

Part 3, verify and hand-off (AC-21 to AC-35). Run the backend with `.\mvnw.cmd spring-boot:run` in `hotel-reservation/` (dev demo data, Mailpit on http://localhost:8025). Every POST needs the CSRF header: get it from `GET /api/v1/auth/csrf` and send the `__Host-XSRF-TOKEN` cookie value back as `X-XSRF-TOKEN`. Book Manila (Kyoto does not offer pay after checkout).

## UI / manual
- [ ] Create an intent with `POST /api/v1/checkout-intents` (pay after checkout, the three current legal ids from `GET /api/v1/legal-documents`), read the code in Mailpit, then `POST /api/v1/checkout-intents/{id}/verify` with `{"code":"<code>"}` → 204 with an empty body. In the database: one `PENDING`, `ONLINE`, `PAY_AFTER_CHECKOUT` reservation with `room_id` null, the intent's guest data and legal ids, one `reservation_nights` row per night, the tax lines, `booked_rooms` up by 1 on each night (not the check-out night), the intent `COMPLETED`, the code `consumed_at` set, a `RESERVATION_CREATED` audit row with `actor_type` `GUEST` → AC-21
- [ ] Create an intent, raise the room type's `price_minor` in the database, then verify → the reservation's totals and nightly rates are the intent's, not the new price → AC-22
- [ ] Verify with a wrong code 4 times → each 400 `CODE_INVALID`; then the right code → 204. On a new intent, 5 wrong codes then the right one → 400 `CODE_EXPIRED`. On a new intent, wait 10 minutes (or set the clock) and send the right code → 400 `CODE_EXPIRED` → AC-23
- [ ] Send 10 verifies for one intent from one IP, then an eleventh → 429 `TOO_MANY_REQUESTS` with `Retry-After`; from another IP the same request is not 429 → AC-24
- [ ] Create an intent, then before verifying turn pay after checkout off for Manila → 409 `PAYMENT_OPTION_NOT_OFFERED`; turn it back on. Repeat with an `OPEN` outstanding balance for the email (409 `OUTSTANDING_BALANCE`), the room type set `INACTIVE` (404), the branch set `INACTIVE` (404). After each refusal no reservation exists, `booked_rooms` is unchanged, and the same code still books once the rule is restored → AC-25
- [ ] For an email with 2 active reservations at verify time → 409 `UNPAID_LIMIT_REACHED`, code still live → AC-25
- [ ] Create an intent, then set `booked_rooms = total_rooms` on its second night → verify gives 409 `ROOM_UNAVAILABLE` and the first night's `booked_rooms` is unchanged → AC-26
- [ ] With an opted in intent, verify → one `marketing_consents` row (granted, source `BOOKING`, the reservation id, the privacy version id, the request IP and browser); with an intent that did not opt in → no row → AC-29
- [ ] The reservation number reads `MNL-<today in Manila, yyMMdd>-<4 characters>` with none of `0 O 1 I L` → AC-30
- [ ] Verify the same completed intent again (right or wrong code) → 204, and no second reservation, no extra email, no inventory change → AC-31
- [ ] `GET /api/v1/checkout-intents/{id}` → `{"status":"OPEN"}` before verify and `{"status":"COMPLETED"}` after, nothing else in the body; an unknown id → 404 → AC-32
- [ ] `POST /api/v1/checkout-intents/{id}/manage-link` on an open intent → 409 `CHECKOUT_NOT_COMPLETED`; after verify → 200 `{"token":"..."}` and `claimed_at` set; a second call → 409 `LINK_ALREADY_CLAIMED` → AC-33
- [ ] Mailpit shows the "Your Esplenin booking is received" email to the guest with the reservation number and a `/manage#token=<token>` link; after it is sent, its `email_outbox.params` is `{}` → AC-34
- [ ] Stop Mailpit, verify a new intent → still 204 and the confirmation email waits as `PENDING` in `email_outbox`; start Mailpit → it is sent on a later run → AC-34
- [ ] `guest_tokens` holds two `MANAGE` rows for the reservation, 64 hex characters each, both expiring at 00:00 Manila time 31 days after the check-out date; neither raw token (from the email or the claim) appears in the app log → AC-35

## Value sourcing
- [ ] Frozen price: change the price and a tax rate between step 1 and verify → the reservation copies `checkout_intents.quote`, not today's price → AC-22
- [ ] Reservation date in the number: book at 16:30 UTC → the number carries the next day (Manila), not the UTC date → AC-30
- [ ] Manage token expiry: a stay checking out on 2026-12-03 in Manila → `expires_at` is the end of 2027-01-02, that is 2027-01-03 00:00 +08:00 (16:00 UTC on 2027-01-02); change `app.booking.manage-link-grace` and the expiry moves with it → AC-35
- [ ] Unpaid limit and verify rate limit come from settings: change `app.booking.max-active-unpaid` or `app.booking.verifies-per-ip-email` and the refusal moves → AC-24, AC-25
- [ ] Consent IP: the row's `ip_address` is the client IP the backend sees (the frontend's forwarded header in staging), not the proxy's → AC-29

## Commands
- [ ] `.\mvnw.cmd test -Dtest=CheckoutVerifyTests` in `hotel-reservation/` → 27 tests pass → AC-21 to AC-35
- [ ] `.\mvnw.cmd test -Dtest=CheckoutVerifyTests#tc006_14*+tc009_06*+tc006_16*+tc006_18*` → the race tests pass; run it a few times → AC-27, AC-28, AC-31, AC-33
- [ ] `.\mvnw.cmd verify` in `hotel-reservation/` → BUILD SUCCESS (443 tests on 2026-12-24) → all

## Part 4, manage view (AC-36 to AC-40, AC-48)
Same backend as above. First book a stay in Manila and claim its link (Part 3 steps), then send the token in the `X-Manage-Token` header. No CSRF header is needed for a GET.

- [x] `GET /api/v1/manage/booking` with the claimed token, then with the token from the Mailpit email → both 200 with the same booking: number, `PENDING`, `UNPAID`, branch, room type and theme names, dates, guests, `priceLines`, `taxLines`, `paidMinor` 0 and `balanceMinor` equal to `totalMinor`. No guest name, email, phone or id in the body → AC-36
- [x] Send no header, an empty one, a made-up token and the reservation number, each once → the same 404 `NOT_FOUND` every time → AC-37, AC-40
- [x] Restart the backend, send 10 wrong tokens → each 404; the next request → 429 `TOO_MANY_REQUESTS` with `Retry-After`; the valid token from the same IP → 429 too. After 15 minutes the valid token gives 200 again (run on 2026-12-24 with `app.booking.rate-limit-window=20s`; at the default, `Retry-After` was 900) → AC-39
- [x] In the database set the token's `expires_at` to one minute from now → 200 until then, 404 after → AC-38
- [x] Set the branch and then the room type `INACTIVE` → the link still gives 200 with their names (set both back) → AC-48
- [x] Value sourcing, prices: change the room type's `price_minor` and the tax rate, wait, open the link again → the same amounts as before → AC-36
- [x] Value sourcing, limit: start the backend with `app.booking.wrong-manage-links-per-ip=2` → the third request after two wrong tokens is 429 → AC-39
- [x] `.\mvnw.cmd test -Dtest=ManageBookingTests` in `hotel-reservation/` → 14 tests pass → AC-36 to AC-40, AC-48
- [x] `.\mvnw.cmd clean verify` in `hotel-reservation/` → BUILD SUCCESS (457 tests on 2026-12-24) → all

## Part 5, manage and confirmed pages (AC-41 to AC-43, AC-49 to AC-51)
Backend with the demo data on 8081, Mailpit, and `pnpm dev` in `frontend/`. `/book` cannot book yet (Part 6), so create and verify the intent through the API as in the steps above. Ticked steps ran on 2026-12-24.

- [x] Open `/booking/<intent id>/confirmed` before the code is verified → "This booking was not finished", no booking data → AC-43
- [x] Verify the code, open the same address → one `POST .../manage-link`, then `/manage` with the banner: reservation number, Pending text and the email note. The address ends as `/manage#token=<token>`, without `&new=1` → AC-42, AC-43
- [x] Read the page → number, both chips, branch, room type, theme, dates, guests, nights, added tax, included tax note, total, paid and balance show; no assigned room, history or review → AC-41
- [x] Compare the amounts with the body of `GET /api/v1/manage/booking` in the browser tools → the same → AC-41
- [x] Reload → same booking, no banner → AC-42
- [x] Open the confirmed address again → "Check your email" → AC-43
- [x] Open the link of the confirmation email in Mailpit → `/manage#token=<token>` opens the booking without a banner → AC-42, AC-50
- [x] Search the request URLs of the hand-off for the claimed token, and the backend log and the `pnpm dev` output for both tokens → none → AC-50
- [x] Press Tab, then Enter on "Skip to content" → the booking stays, and the address holds the token again → AC-42
- [x] Set the reservation to `CANCELLED`, then `NO_SHOW` in the database → chip and reason show, Pay balance and Cancel are off, Invoice still answers "not available yet" → AC-51
- [x] Stop the backend, open the link → retry state; start it, press "Try again" → the booking, without a reload → AC-49
- [x] `pnpm exec playwright test e2e/manage-pages.spec.ts` in `frontend/` → 8 tests pass, no backend needed → AC-41 to AC-43, AC-49 to AC-51
- [x] `pnpm lint` and `pnpm build` in `frontend/` with no backend → both pass → AC-46 (Part 5 pages)
- [x] `.\mvnw.cmd clean verify` in `hotel-reservation/` → BUILD SUCCESS (458 tests) → AC-50

## Part 6, /book and the code step (AC-44 to AC-47, AC-52 to AC-57)
Backend with the demo data on 8081, Mailpit, and `pnpm dev` in `frontend/`. Ticked steps ran on 2026-12-24 against a throwaway database.

- [x] `pnpm exec playwright test e2e/booking-flow.spec.ts` (set `MAILPIT_URL` when Mailpit is not on 8025) → one real booking with a new email, the code from Mailpit, then `/manage` with the banner → AC-47, AC-45
- [x] `pnpm exec playwright test e2e/booking-pages.spec.ts` → 49 tests pass; the backend draws the page, every POST is mocked → AC-44, AC-45, AC-52 to AC-57
- [x] Open `/book` for a Kyoto room → one message says the hotel cannot be booked online yet, the button is off → AC-52
- [x] Open `/book` with a badly written and with an unknown room type id → 404 for both, the badly written one also with the backend stopped → AC-44
- [x] Fill the form, then make another terms version current in the database and submit → 409, the message asks to accept again, the box is unticked, the form stays filled, and the next request carries the new version id → AC-55
- [x] Fill the form, then turn pay after checkout off for the branch in the database and submit → 409, the option disappears, the button is off, the form stays filled → AC-55
- [x] Fill the form, freeze the database, submit with a `LEGAL_VERSION_CHANGED` answer, then unfreeze it and press "Try again" → the retry state, then the form filled as before with the box unticked → AC-55
- [x] Leave one legal document without a current version → "Booking is not available" and no form; `legal-unpublished.spec.ts` checks it too when every version is dated in the future → AC-44
- [x] Set every night of the room type to fully booked → "This room is sold out" on `/book` and `/book/payment` → AC-44
- [x] Stop the backend → both pages show the retry state and "Try again"; `legal-down.spec.ts` checks it too → AC-44
- [x] Search the backend log for the guest's email and phone → none → AC-53
- [x] `pnpm lint` and `pnpm build` in `frontend/` with no backend → both pass; no booking page imports sample data → AC-46
- [ ] Go through `/book` and the dialog with a screen reader → messages and the new code notice are read out → AC-45, AC-55

## Acceptance-criteria coverage
- AC-21 step 1 of UI and tc009_02 · AC-22 step 2, Value sourcing 1, tc006_11 · AC-23 step 3, tc009_04, tc009_07 · AC-24 step 4, tc009_05 · AC-25 steps 5 and 6, tc006_12 · AC-26 step 7, tc006_13 · AC-27 tc006_14 · AC-28 tc009_06 · AC-29 step 8, tc019_01 · AC-30 step 9, Value sourcing 2, tc006_15 · AC-31 step 10, tc006_16 · AC-32 step 11, tc006_17 · AC-33 step 12, tc006_18 · AC-34 steps 13 and 14, tc011_01, tc011_04 · AC-35 step 15, Value sourcing 3, tc012_04
- AC-36 Part 4 steps 1 and 6, tc012_01, tc012_08 · AC-37 step 2, tc012_01 · AC-38 step 4, tc012_02 · AC-39 steps 3 and 7, tc012_06 · AC-40 step 2, tc006_20, tc012_03, tc012_05 · AC-48 step 5, tc012_07
- AC-41 Part 5 steps 3 and 4 · AC-42 steps 2, 5, 7 and 9 · AC-43 steps 1, 2 and 6, tc012_03 · AC-49 step 11 · AC-50 steps 7 and 8 · AC-51 step 10 · all six also in `manage-pages.spec.ts`
- AC-44 Part 6 steps 2, 4, 8, 9 and 10 · AC-45 steps 1 and 2 · AC-46 step 12 · AC-47 step 1 · AC-52 steps 2 and 3 · AC-53 steps 2 and 11 · AC-54, AC-56 and AC-57 step 2 · AC-55 steps 2, 5, 6 and 7 · tests TC-006-21 to TC-006-46
- AC-1 to AC-20 (Parts 1 and 2) have no steps here yet
