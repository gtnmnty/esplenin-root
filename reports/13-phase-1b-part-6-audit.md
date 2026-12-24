# Audit Report — Phase 1b Part 6 (/book and the code step)

Audited folder: `frontend/features/booking` and the rest of the uncommitted Part 6 changes on `feature/6-book-code-step`, base `origin/main`. `features/booking/{book-form.tsx,checkout-api.ts,code-dialog.tsx,load-booking.tsx,quote.ts,stay.ts,stay-summary.tsx}`, `app/book/page.tsx`, `app/book/payment/page.tsx`, `app/rooms/[roomTypeId]/page.tsx`, `components/shared/modal.tsx`, `features/legal/api.ts`, `features/rooms/{api.ts,sample-data.ts}`, `messages/en/booking.json`, `e2e/{booking-pages,booking-flow}.spec.ts`
Date: 2026-12-24
Files reviewed: 41 (17 in the change. 19 more in `frontend/`: `lib/api.ts`, `lib/backend.ts`, `app/providers.tsx`, `next.config.ts`, `proxy.ts`, `features/booking/{booking-frame,notice-button,facts,manage-client}.tsx`, `features/guest-site/{search.ts,styles.ts,retry-state.tsx}`, `features/legal/docs.ts`, `features/rooms/{stay.ts,stay-rail.tsx}`, `components/shared/{form-field,price-breakdown,states}.tsx`, `app/history/[token]/page.tsx`. 5 in `hotel-reservation/`, to check what the API answers: `CheckoutIntentController`, `CheckoutIntentService`, `CreateCheckoutIntentRequest`, `OutstandingBalanceService`, `application.yaml`. Read in part only: `stay-rail.tsx`, `states.tsx`, `app/history/[token]/page.tsx`, `CheckoutIntentService`, `application.yaml`)

Not read again: `features/booking/{manage-api.ts,manage-view.tsx,claim-view.tsx}`, unchanged by Part 6 and covered by report 12. The country list and the phone clean-up were run in Node 24 with the code's own expressions. A form post without JavaScript was sent to the existing production build with no backend: it answers 200 and shows the page again, so it is not a finding. No other test was run for this audit.

## Summary

| Severity | Count |
| --- | --- |
| Critical | 0 |
| High | 0 |
| Medium | 1 |
| Low | 9 |
| **Total** | 10 |

## Critical

None found

## High

None found

## Medium

### M-1 — A guest can book at a price the page never showed

- **Category:** Functionality
- **Location:** `frontend/features/booking/book-form.tsx` lines 182-200; `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/reservations/CheckoutIntentService.java` lines 107-130
- **Status:** Confirmed by reading both sides. Not reproduced with a live price change.
- **Problem:** `/book` shows the price from the moment the page was rendered. The API makes a new quote at step 1 and freezes that one, but it answers with the intent id only. The code dialog and the code email show no price either. If a rate or a tax changes while the form is open, the guest confirms a total they have not seen. They learn it on the manage page, after the reservation exists. Spec 02 has the page send the legal version ids "because the guest might not have seen" the current ones, but it has no such rule for the price, and no decision about it is recorded. Medium and not High because the server's own price is always used, nothing is paid now, and the guest can cancel for free.
- **How to fix it:**
  1. Ask the owner which behavior is wanted. AC-53 says the create request carries no price and AC-6 says the answer holds the id only, so either fix changes the spec.
  2. Option A: return the frozen total and currency with the 201, and show it in the code dialog. The server still decides every amount, so the invariant "never trust client values" holds.
  3. Option B: send the total the page showed, only to compare it. On a difference, answer with a new 409 code and handle it as a `"reload"` refusal in `checkout-api.ts`, so the new price is shown before the guest confirms.
  4. Add the acceptance criterion and a test that changes the price between the page load and step 1.
- **Solution:** Depends on the decision in step 1, so no code is given.

## Low

### L-1 — "(0)" in a phone number is saved as part of the number

- **Category:** Functionality
- **Location:** `frontend/features/booking/book-form.tsx` lines 31-35
- **Status:** Confirmed. `+44 (0)20 7946 0000` becomes `+4402079460000` and passes the check.
- **Problem:** The form removes brackets but keeps what is inside them. Many British and German guests write the national zero as `(0)`, and it must not be dialed after the country code. The guest gets no error, and the hotel saves a number that may not connect.
- **How to fix it:**
  1. Remove `(0)` before the separators are removed.
  2. Add a phone with `(0)` to TC-006-24.
- **Solution:**

  Before:
  ```ts
  .transform((v) => v.replace(/[\s.()[\]\-\u2010-\u2015]/g, ""))
  ```
  After:
  ```ts
  // "(0)" is the national zero: it is not dialed after the country code.
  .transform((v) => v.replace(/\(0\)/g, "").replace(/[\s.()[\]\-\u2010-\u2015]/g, ""))
  ```

### L-2 — A request that never answers locks the guest in the code dialog

- **Category:** Functionality
- **Location:** `frontend/features/booking/code-dialog.tsx` lines 50-54 and 185-193; `frontend/features/booking/checkout-api.ts` lines 12-30; `frontend/lib/api.ts` line 36
- **Status:** Confirmed that no limit is set in this code. How long a browser or a proxy waits before it gives up was not measured.
- **Problem:** While a request runs, Escape, the close button and all three dialog buttons do nothing. That is intended, but the browser calls have no timeout, unlike the server reads in `lib/backend.ts` (5 seconds). On a bad mobile connection the guest can only wait or reload, and a reload loses the form. The "Confirm booking" button on the page has the same wait. Low and not Medium because the browser or a proxy ends the request at some point, and the general message then appears.
- **How to fix it:**
  1. Pass a timeout signal with the three calls. `api()` already hands `init` to `fetch`, and a timeout is not an `ApiError`, so the general message shows and the dialog opens up again.
  2. Choose the limit with the owner, because no document gives one. A repeat is safe after a timeout: create uses its key, and verify answers quietly for a finished checkout. A repeated "Send a new code" can send a second email.
  3. The CSRF read in `lib/api.ts` line 26 takes no `init`, so this change does not cover it. It runs only when the cookie is missing.
- **Solution:** Shown for one call. `createCheckout` and `sendNewCode` need the same line.

  Before:
  ```ts
  await api(`/checkout-intents/${checkoutId}/verify`, {
      method: "POST",
      body: JSON.stringify({ code }),
  });
  ```
  After:
  ```ts
  await api(`/checkout-intents/${checkoutId}/verify`, {
      method: "POST",
      body: JSON.stringify({ code }),
      signal: AbortSignal.timeout(TIMEOUT_MS),
  });
  ```

### L-3 — The form is lost when the reload after a refusal cannot show it

- **Category:** Functionality
- **Location:** `frontend/features/booking/book-form.tsx` lines 174-177; `frontend/app/book/page.tsx` lines 43 and 53-60
- **Status:** Confirmed by reading. Not reproduced in a browser.
- **Problem:** `LEGAL_VERSION_CHANGED` and `PAYMENT_OPTION_NOT_OFFERED` call `router.refresh()`. If the backend does not answer that one read, the page returns the retry state in place of `BookForm`, so React removes the form and everything typed in it. "Try again" then brings back an empty form. AC-55 says each refusal keeps the form filled. The two events must happen together, so it is rare.
- **How to fix it:**
  1. Keep the typed values outside the part that the refresh replaces, for example in a small client component around the page content, and pass them to `BookForm` as its default values. Do not use browser storage: TC-006-36 forbids guest details there.
  2. Leave the terms box unticked when the values come back after `LEGAL_VERSION_CHANGED`.
  3. Or accept the case and note it in Spec 02 next to AC-55.

### L-4 — The balance message tells a stranger what the backend avoids saying

- **Category:** Data leak
- **Location:** `frontend/messages/en/booking.json` line 667; `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/billing/OutstandingBalanceService.java` lines 19-25
- **Status:** Confirmed
- **Problem:** The backend words this refusal with care: "This email address cannot book online right now", so that "a stranger who types an email learns nothing more than 'refused'". The page replaces it with "You have an unpaid balance from an earlier stay". This check runs before the code step, so anyone who fills the form with another person's email reads that the person owes the hotel money. Low because Spec 02 already accepts this check at submit behind the rate limits, and because the error code itself still gives the answer to someone who reads the API response.
- **How to fix it:**
  1. Ask the owner which wording is wanted. The guest who really owes money loses a clear reason with the neutral text.
  2. If neutral, use the backend's sentence. It is still a message of its own, as AC-55 asks.
  3. Change the expected text in `e2e/booking-pages.spec.ts` line 383, and the `/unpaid/` checks of TC-006-29 (lines 490 and 501) for this code.
- **Solution:**

  Before:
  ```json
  "OUTSTANDING_BALANCE": "You have an unpaid balance from an earlier stay. Please pay it before you book.",
  ```
  After:
  ```json
  "OUTSTANDING_BALANCE": "This email address cannot book online right now. Please contact the hotel.",
  ```

### L-5 — Some links back to the room drop the guest's stay

- **Category:** Functionality
- **Location:** `frontend/features/booking/load-booking.tsx` lines 30, 33 and 44; `frontend/app/book/page.tsx` line 72
- **Status:** Confirmed
- **Problem:** The form's "Back to the room" link keeps the dates and guests. The sold-out, "Pick your stay again" and retry screens link to the room without them. "Booking is not available" shows two links with the same words and different targets: the top one keeps the stay, the button does not. With the stay in the address, the room page also names the reason, such as a check-in date that is too far ahead.
- **How to fix it:**
  1. Build the room link in `loadBooking` from the well-formed parts of the search.
  2. Use `back.href` for the button in `app/book/page.tsx`.
- **Solution:** `readSearch` and `searchHref` come from `@/features/guest-site/search`.

  Before:
  ```tsx
  // load-booking.tsx
  const room = `/rooms/${params.roomType}`;

  // app/book/page.tsx
  href={room}
  ```
  After:
  ```tsx
  // load-booking.tsx
  const { checkIn, checkOut, guests } = readSearch(params);
  const room = searchHref(
      { branch: loaded?.branch.code, checkIn, checkOut, guests },
      `/rooms/${params.roomType}`,
  );

  // app/book/page.tsx
  href={back.href}
  ```

### L-6 — The country list holds seven codes that are not in ISO 3166-1

- **Category:** Functionality
- **Location:** `frontend/features/booking/stay.ts` lines 80-98
- **Status:** Confirmed. The list has 256 entries, and seven of them are `AC`, `CP`, `CQ`, `DG`, `EA`, `IC` and `TA`.
- **Problem:** The comment promises "every ISO 3166-1 alpha-2 country", and the schema file defines `guest_country_code` as ISO 3166-1 alpha-2, used for reports. The runtime also names codes that are only reserved, such as Canary Islands (`IC`), and Ceuta & Melilla (`EA`), which belong to Spain. The backend checks only for two capital letters, so these codes are saved.
- **How to fix it:**
  1. Add the seven codes to the excluded set.
  2. Correct its comment: the set holds codes that ISO 3166-1 does not assign. People do live in some of these places.
- **Solution:**

  Before:
  ```ts
  // Region codes that are not countries a guest lives in.
  const notCountries = new Set(["EU", "EZ", "UN", "ZZ", "QO", "XA", "XB", "XK"]);
  ```
  After:
  ```ts
  // Region codes the runtime names that ISO 3166-1 does not assign to a country.
  const notCountries = new Set([
      "AC", "CP", "CQ", "DG", "EA", "EU", "EZ", "IC", "QO", "TA", "UN", "XA", "XB", "XK", "ZZ",
  ]);
  ```

### L-7 — The legal versions are read only after the price

- **Category:** Functionality
- **Location:** `frontend/app/book/page.tsx` lines 42 and 53
- **Status:** Confirmed. The extra time was not measured.
- **Problem:** The page waits for the room, then the quote, then the legal documents. The last read needs nothing from the first two, so every visit pays for one more round trip to the backend. When the backend is slow, each step can take up to 5 seconds before it counts as down.
- **How to fix it:**
  1. Start both reads together, after the search params are known.
  2. Check `booking.screen` first, as now, so the order of the screens stays the same.
- **Solution:**

  Before:
  ```tsx
  const booking = await loadBooking(await searchParams, t("book.title"));
  if ("screen" in booking) return booking.screen;
  // ...
  const documents = await unlessDown(listLegalDocuments());
  if (!documents) {
  ```
  After:
  ```tsx
  const params = await searchParams;
  const [booking, documents] = await Promise.all([
      loadBooking(params, t("book.title")),
      unlessDown(listLegalDocuments()),
  ]);
  if ("screen" in booking) return booking.screen;
  // ...
  if (!documents) {
  ```

### L-8 — The rooms sample file is kept for two names, and its header is out of date

- **Category:** Maintainability
- **Location:** `frontend/features/rooms/sample-data.ts` lines 1-288; used only by `frontend/app/history/[token]/page.tsx` lines 21 and 214-215
- **Status:** Confirmed
- **Problem:** Part 6 removed the last booking page that used this file. The history page is the only one left, and it reads only `name` from `getBranch` and `getRoomType`. The prices, photos, amenities, booking limits and descriptions are not read anymore, and they repeat values the API now owns. The header still says "sample data until the rooms API exists", but that API exists.
- **How to fix it:**
  1. Move the branch and room names the history sample needs into `features/history/sample-data.ts`, as fields of each sample booking.
  2. Read those fields in `app/history/[token]/page.tsx`, and delete `features/rooms/sample-data.ts`.
  3. Or keep it until 1e replaces the history page, and correct the header to say so.

### L-9 — `TaxLine.inclusive` is written and never read

- **Category:** Readability
- **Location:** `frontend/features/booking/stay.ts` lines 47-53; `frontend/features/booking/quote.ts` line 45
- **Status:** Confirmed. The only reader of `quote.included` is `stay-summary.tsx` lines 64-68, and it uses `id`, `name` and `amountMinor`.
- **Problem:** Every line in `included` is inclusive by definition, so the field is always `true`. It suggests that a reader must check it. It was there before Part 6.
- **How to fix it:**
  1. Remove the field from the type and from `loadQuote`.
- **Solution:**

  Before:
  ```ts
  // stay.ts
  amountMinor: number;
  /** Already inside the nightly price: listed, not added to the total. */
  inclusive: boolean;

  // quote.ts
  amountMinor: line.amountMinor,
  inclusive: true,
  ```
  After:
  ```ts
  // stay.ts
  amountMinor: number;

  // quote.ts
  amountMinor: line.amountMinor,
  ```

## Top Priorities

1. M-1 — The guest can confirm a total that no page showed. It needs an owner decision before cards arrive in 1c.
2. L-1 — A common way to write a phone number is saved wrong, with no error.
3. L-2 — A request without an answer leaves no way out of the code dialog except a reload.
4. L-4 — The page undoes the backend's careful wording about a person's debt. It needs an owner decision.
5. L-3 — A refusal followed by a backend failure empties the form, against AC-55.
