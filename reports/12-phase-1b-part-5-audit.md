# Audit Report — Phase 1b Part 5 (manage and confirmed pages)

Audited folder: the uncommitted Part 5 changes on `feature/6-manage-pages`, base `origin/main`, in both code repos. `frontend/`: `features/booking/{manage-api.ts,manage-view.tsx,claim-view.tsx,stay.ts}`, `app/manage/page.tsx`, `app/booking/[checkoutId]/confirmed/page.tsx`, `app/history/[token]/page.tsx`, `features/history/sample-data.ts`, `messages/en/booking.json`, `e2e/{manage-pages,booking-pages}.spec.ts`, and the deleted `app/manage/[token]/page.tsx`, `features/booking/sample-data.ts`, `features/rooms/pricing.ts`. `hotel-reservation/`: `reservations/ReservationService.java`, `reservations/dto/ManageLinkResponse.java`, `CheckoutVerifyTests.java`
Date: 2026-12-24
Files reviewed: 50 (17 in the change: 11 changed or new frontend files, 3 deleted, 3 backend. 33 more followed from them: `lib/api.ts`, `lib/backend.ts`, `app/providers.tsx`, `app/layout.tsx`, `next.config.ts`, `proxy.ts`, `i18n/request.ts`, `playwright.config.ts`, the shared components the two views use, `features/booking/{manage-client,notice-button,booking-frame,facts,quote}`, `features/guest-site/guest-shell.tsx`; in the backend the manage token service, the manage booking controller, service, mapper and DTOs, the claim in `CheckoutIntentService`, its repository query and controller, the access cookie filter, the public routes in `SecurityConfig`, the name lookups and the confirmation email template)

Library behaviour was read in the installed source, not taken from memory: `@tanstack/query-core` 5.108.4 (`queryObserver.ts`, `query.ts`) and `next` 16.4.6 (`client/components/app-router.js`, `layout-router.js`, `router-reducer/reducers/restore-reducer.js`, `router-reducer/fetch-server-response.js`, `client/flight-data-helpers.js`, `client/components/navigation.js`). `pnpm exec tsc --noEmit --incremental false` and `eslint` on the changed files both exit clean. No server, Docker or test suite was run.

## Summary

| Severity | Count |
| --- | --- |
| Critical | 0 |
| High | 0 |
| Medium | 0 |
| Low | 5 |
| **Total** | 5 |

## Critical
None found

## High
None found

## Medium
None found

## Low

### L-1 — A 404 that does not come from the API is shown as "wrong link" and "unknown checkout"

- **Category:** Functionality
- **Location:**
  - `frontend/features/booking/manage-view.tsx` line 82
  - `frontend/features/booking/claim-view.tsx` lines 55-56
  - `frontend/lib/api.ts` lines 39-47 (`toError`: a body without a `code` becomes `"UNKNOWN"`)
  - `frontend/next.config.ts` lines 28-33 (the `/api/*` forward exists in development only)
- **Status:** Confirmed in the code. Whether the staging or production forwarder can answer 404 could not be checked: it is not built yet (Phase 0 Part 5 is deferred).
- **Problem:**
  - Both pages decide on the status alone. Every 404 becomes a final state without a retry button: "This link does not work ... An old or incomplete link cannot show a booking" on `/manage`, and "We cannot find this checkout. It may have expired" on the confirmed page.
  - The backend's own 404 always carries `code: "NOT_FOUND"` (`ManageBookingService.wrongLink`, `CheckoutIntentService.notFound`). A 404 from anything in front of it carries no such code. Today that already happens with `pnpm build` and `pnpm start`: `rewrites()` returns `[]` outside development, so `/api/v1/manage/booking` is the Next.js 404 page and every valid link is called wrong.
  - Scenario: the `/api/*` forward is missing or points at the wrong path after a deploy. A guest who just booked lands on the confirmed page and reads that the checkout may have expired. A guest with a valid emailed link reads that the link is old or incomplete, and may throw the email away. In both cases the claim or the booking is untouched and a retry would work once the forward is fixed.
  - AC-49 says "the API's 404", so the retry state is the right one for a 404 the API did not send.
  - Low, not Medium: it needs a broken forwarder, and nothing is lost on the server.
- **How to fix it:**
  1. Treat a 404 as final only when its code is `NOT_FOUND`. The local shape checks in `manage-api.ts` already use that code, so they keep their states.
  2. Leave the 400 as it is: the server can refuse a header before the handler runs, with no code in the body.
  3. Add one case to `e2e/manage-pages.spec.ts` for each page: a 404 without a code shows the retry state. The existing 404 mocks already send `code: "NOT_FOUND"` (lines 317 and 382).
- **Solution:**

  `manage-view.tsx`, before:
  ```tsx
  } else if (error instanceof ApiError && (error.status === 404 || error.status === 400)) {
  ```
  After:
  ```tsx
  } else if (
      error instanceof ApiError &&
      // Only the API's own 404 is a wrong link. A 404 from a proxy is a call that failed.
      ((error.status === 404 && error.code === "NOT_FOUND") || error.status === 400)
  ) {
  ```

  `claim-view.tsx`, before:
  ```tsx
  : error.status === 404
    ? "unknown"
  ```
  After:
  ```tsx
  : error.status === 404 && error.code === "NOT_FOUND"
    ? "unknown"
  ```
  Not run: this audit is read only.
- **Resolution (2026-12-24):** fixed as above, with a 404 without a code in the retry tests of both pages. The running API sends `NOT_FOUND` on both 404s.

### L-2 — The sample history page now links to `/manage` with tokens that reach the real API

- **Category:** Functionality
- **Location:**
  - `frontend/app/history/[token]/page.tsx` line 228
  - `frontend/features/history/sample-data.ts` lines 38, 49, 60, 71
  - `frontend/features/booking/manage-api.ts` lines 4 and 40 (the shape check)
- **Status:** Confirmed
- **Problem:**
  - The change turned the "Open" links of `/history/demo-history` into `/manage#token=<sample token>`. The sample bookings no longer exist, so all four links end in "This link does not work".
  - Two of the four sample tokens pass the shape check (20 to 200 URL-safe characters): `demo-manage-approved` has 20 characters and `demo-manage-cancelled` has 21. The page sends them to `GET /api/v1/manage/booking`, the backend answers 404, and each click uses one of the IP's 10 wrong links (`ManageBookingService.wrongLink`). The other two have 19 characters and make no call.
  - Scenario: a visitor on the sample history page opens the Approved and the Cancelled booking a few times. After 10 such clicks in 15 minutes, every manage link from that IP is refused with 429, valid ones included.
  - Spec 02 keeps `/history/[token]` on sample data until 1e, so the dead links themselves are expected. The API calls are not.
  - Low: sample data only, and 1e replaces the page.
- **How to fix it:**
  1. Make sure no sample token has the shape of a real one, so no sample link calls the API. The shortest change is to shorten the two tokens. Nothing else reads these values.
  2. Or, if the owner prefers no dead link at all until 1e, show "Open" as a "not available yet" button (`NoticeButton`). That is a product choice, so ask first.
- **Solution:**

  `features/history/sample-data.ts`, before:
  ```ts
  manageToken: "demo-manage-approved",
  ```
  ```ts
  manageToken: "demo-manage-cancelled",
  ```
  After:
  ```ts
  // Shorter than a real token, so the manage page shows the wrong link state without a call.
  manageToken: "demo-approved",
  ```
  ```ts
  manageToken: "demo-cancelled",
  ```
- **Resolution (2026-12-24):** fixed; all four sample tokens are shortened (`demo-pending`, `demo-approved`, `demo-cancelled`, `demo-no-show`).

### L-3 — The "too many attempts" state has no way to try again

- **Category:** Functionality
- **Location:** `frontend/features/booking/manage-view.tsx` lines 90-99 (and lines 70-72, which turn every automatic repeat off)
- **Status:** Confirmed
- **Problem:**
  - A 429 shows "Please try again in N minutes" with no button. The query never repeats by itself (`retryOnMount`, `refetchOnWindowFocus` and `refetchOnReconnect` are off, and `retry` is off in `app/providers.tsx`), so the state stays until the guest reloads the page.
  - Scenario: a guest on shared hotel Wi-Fi opens a valid link while the IP is blocked by someone else's wrong links. The page says to try again in 14 minutes. The guest comes back to the tab after that time and nothing on the page can retry.
  - A retry here is safe: the backend checks the block first and uses no attempt while the IP is blocked (`ManageBookingService.view`, lines 45-48), and a valid link never uses one.
  - AC-49 asks only for the text, so this is a gap in use, not a break of the spec. Low.
- **How to fix it:**
  1. Give the 429 state the same retry button as the retry state.
- **Solution:**

  Before:
  ```tsx
  <ErrorState
      title={t("manage.limitTitle")}
      description={t("manage.limitText", {
          minutes: Math.ceil((error.retryAfterSeconds ?? 0) / 60),
      })}
      className={stateCard}
  />
  ```
  After:
  ```tsx
  <ErrorState
      title={t("manage.limitTitle")}
      description={t("manage.limitText", {
          minutes: Math.ceil((error.retryAfterSeconds ?? 0) / 60),
      })}
      onRetry={() => refetch()}
      className={stateCard}
  />
  ```
  The 429 loop in `e2e/manage-pages.spec.ts` (lines 396-407) checks the texts only and still passes.
- **Resolution (2026-12-24):** fixed as above; the test lifts the limit and opens the booking with "Try again".

### L-4 — `ReviewForm` and its messages are dead code after the old manage page was deleted

- **Category:** Maintainability
- **Location:**
  - `frontend/features/booking/manage-client.tsx` lines 79-141 (`reviewSchema`, `ReviewForm`) and the imports only they use (lines 3, 4, 8, 9, 10)
  - `frontend/messages/en/booking.json` lines 731-738 (`Booking.review`)
- **Status:** Confirmed. A search of `app/`, `features/`, `components/`, `lib/` and `e2e/` finds no import of `ReviewForm`.
- **Problem:** The deleted `app/manage/[token]/page.tsx` was the only user of `ReviewForm`. The change removed the history timeline and its `events` messages, but left the review form, its schema, its imports and six messages. Spec 02 hides the review section until it has data (reviews are Phase 5), and the new page test asserts the form is absent.
- **How to fix it:**
  1. Delete `reviewSchema` and `ReviewForm` from `manage-client.tsx`, with the imports that become unused (`zodResolver`, `Star`, `Controller`, `useForm`, `z`, `FieldError`, `TextareaField`). Keep `focusRing`: `CancelBooking` uses it.
  2. Delete the `Booking.review` block from `messages/en/booking.json`. Keep `book.errors.tooLong`: check that `book-form.tsx` still uses it before touching it.
  3. Run `pnpm lint` and `pnpm exec tsc --noEmit`.
  4. If the owner wants the form kept for Phase 5, leave it and say so in one comment line above it.
- **Resolution (2026-12-24):** deleted, with its schema, imports and messages. Reviews get a new form in their own phase; git keeps this one.

### L-5 — Test names cite finding ids that only a git-ignored file explains

- **Category:** Readability
- **Location:** `frontend/e2e/manage-pages.spec.ts` lines 177, 193 and 223
- **Status:** Confirmed. `F-1` to `F-4` are defined only in `.loop/findings.md`, and `.gitignore` line 8 ignores `.loop/`.
- **Problem:** "AC-42, F-1, F-4 ..." and "F-2, F-3 ..." point at ids no one can look up from the repository. The AC and TC ids in the other titles resolve to Spec 02 and `context/test-cases.md`; these do not.
- **How to fix it:**
  1. Drop the `F-n` ids. The words after them already say what is tested.
- **Solution:**

  Before:
  ```ts
  test("AC-42, F-1, F-4 the new-booking banner, the skip link and a second pasted link", async ({ page }) => {
  ```
  ```ts
      // F-1: "#main" replaces the fragment for a moment. The booking and the link must survive it.
  ```
  ```ts
  test("F-2, F-3 a joined fragment opens the last link, and a page that comes back shows no earlier one", async ({
  ```
  After:
  ```ts
  test("AC-42 the new-booking banner, the skip link and a second pasted link", async ({ page }) => {
  ```
  ```ts
      // "#main" replaces the fragment for a moment. The booking and the link must survive it.
  ```
  ```ts
  test("a joined fragment opens the last link, and a page that comes back shows no earlier one", async ({
  ```
  The second title gets no AC id: no criterion names a joined fragment.
- **Resolution (2026-12-24):** fixed as above.

## Top Priorities
1. L-1 — A broken `/api/*` forward tells guests with a valid link or a fresh booking that it does not exist, with no retry.
2. L-2 — Two sample links spend real wrong-link attempts of the visitor's IP.
3. L-3 — One prop gives a blocked guest a way forward without a reload.
4. L-4 — Delete the unused review form and its messages, or record that it is kept for Phase 5.
5. L-5 — Three test lines to reword.
