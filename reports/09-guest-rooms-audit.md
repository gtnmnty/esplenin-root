# Audit Report — Guest Rooms (room page, price box, API reads, results)

Audited folder: `frontend/features/rooms`
Date: 2026-12-18
Files reviewed: 7 (`api.ts`, `gallery.tsx`, `pricing.ts`, `room-results.tsx`, `sample-data.ts`, `stay-rail.tsx`, `stay.ts`). The audit read the working tree, which includes the uncommitted review fixes on `fix/3-room-page-review`. Callers outside the folder (`lib/backend.ts`, `app/rooms/[roomTypeId]/page.tsx`, `features/booking/stay.ts`) were read for context only.

## Summary

| Severity | Count |
| --- | --- |
| Critical | 0 |
| High | 0 |
| Medium | 1 |
| Low | 5 |
| **Total** | **6** |

## Critical
None found

## High
None found

## Medium

### M-1 — The room page and `/book` price a stay with two different code paths

- **Category:** Functionality
- **Location:** `frontend/features/rooms/pricing.ts` lines 26-69 (used by `frontend/features/booking/stay.ts` `previewQuote`, line 72)
- **Status:** Confirmed
- **Problem:** The room page now shows the server's quote (`stay-rail.tsx` lines 32-47). The booking pages still compute the price in the browser code from sample tax rules (`quoteStay`). The local copy ignores several rules the server applies, so two pages in one booking journey can show different totals:
  - Rule validity dates: a tax that changes mid-stay is charged per rule for its own nights (Spec 01 AC-27). `quoteStay` applies each tax to every night.
  - Switched-off, expired and `EXTRAS` rules (AC-28) do not exist in the sample data, so they can never be reflected.
  - Tax rules staff edit later are not in the sample at all.

  With today's demo data the two agree (checked by hand: Manila VAT 12% included and service charge 10%; Kyoto consumption tax 10% included and 200 per person per night), so nothing is wrong yet. The risk starts when a tax rule changes. Money shown to a guest is the severe part, which is why this is Medium and not Low. It is not exploitable, because `previewQuote` is documented as display only (`booking/stay.ts` lines 67-71) and the server prices the real booking.
- **How to fix it:**
  1. Add `downPaymentMinor` (nullable int) to the `quote` schema in `api.ts`. The API already sends it.
  2. In the booking pages, replace `previewQuote` with a server-side read through `getQuote`, mapped to `BookingQuote`.
  3. Delete `pricing.ts` once nothing imports it.
  4. If step 2 cannot be done before Part 1b, keep the preview and add a test that compares `quoteStay` against `GET /quote` for the demo rooms. Then a rule change fails a test instead of reaching a guest.
- **Solution:** This depends on how the `/book` pages call `previewQuote` (client or server component). I did not audit them. If they are server components, the change has this shape:

  Before:
  ```ts
  export function previewQuote(stay: BookingStay): BookingQuote {
      const quote = quoteStay(stay.roomType, stay.branch, stay.nights, stay.guests);
      // ...
  }
  ```
  After (sketch):
  ```ts
  export async function loadQuote(stay: BookingStay): Promise<BookingQuote | null> {
      const query = new URLSearchParams({
          checkIn: stay.checkIn,
          checkOut: stay.checkOut,
          guests: String(stay.guests),
      });
      const result = await unlessDown(getQuote(stay.roomType.id, query.toString()));
      if (!result?.ok) return null;
      const quote = result.data;
      return {
          breakdown: {
              currency: quote.currency,
              stay: [{ nights: quote.nights, rateMinor: quote.nightlyMinor, amountMinor: quote.subtotalMinor }],
              taxes: quote.taxLines
                  .filter((line) => !line.inclusive)
                  .map((line) => ({ name: line.name, amountMinor: line.amountMinor })),
              totalMinor: quote.totalMinor,
          },
          included: [], // map the inclusive lines to `TaxLine`
          totalMinor: quote.totalMinor,
          downPaymentMinor: quote.downPaymentMinor,
      };
  }
  ```

## Low

### L-1 — Room ids go into the backend path with no check or encoding

- **Category:** Security
- **Location:** `frontend/features/rooms/api.ts` lines 117 and 120-122
- **Status:** Confirmed
- **Problem:** `getRoomType(id)` and `getQuote(id, …)` build `/room-types/${id}` from the argument. The only caller today, `app/rooms/[roomTypeId]/page.tsx`, checks the UUID shape first, so there is no hole now. The functions themselves trust it. A later caller that passes a raw URL value such as `../branches` would change which backend path is read. The backend is public and read-only, so the impact is limited to wrong data in a page. The level is Low for that reason.
- **How to fix it:**
  1. Encode the id inside both functions.
- **Solution:**

  Before:
  ```ts
  export const getRoomType = cache((id: string) => backendGet(`/room-types/${id}`, roomType));
  ```
  After:
  ```ts
  export const getRoomType = cache((id: string) =>
      backendGet(`/room-types/${encodeURIComponent(id)}`, roomType),
  );
  ```
  Do the same for `/room-types/${encodeURIComponent(id)}/quote?${query}` in `getQuote`.

### L-2 — Every homepage and `/rooms` view reads the whole room type list

- **Category:** Functionality (efficiency)
- **Location:** `frontend/features/rooms/api.ts` lines 98-114 and 130-144 (`loadSearchOptions` calls `listRoomTypes("")`)
- **Status:** Confirmed
- **Problem:** The guest dropdown limit is the highest `maxGuests` of each branch, so each view loads every room type in pages of 100, one page after the other, with no caching and no rate limit. With 10 room types this is one extra request, and Spec 01 records it as a decision with a later endpoint as the fix. The cost grows with the catalog and with anonymous traffic. Low, because it is a recorded decision and the size is small today.
- **How to fix it:**
  1. When the catalog grows past one page, add a small endpoint (or a `maxGuests` field on `GET /branches`), as the spec already says.
  2. Until then, cache the list with the framework's cache (the project has `cacheComponents` on). That needs a decision on how stale the guest limit may be, which the spec does not give.
- **Solution:** Not given. It needs a backend decision, or a decision on how long the guest limit may be stale.

### L-3 — The default guest count of 2 is repeated

- **Category:** Maintainability
- **Location:** `frontend/features/rooms/stay-rail.tsx` line 63; `frontend/features/rooms/room-results.tsx` line 46. Outside the folder: `features/booking/stay.ts` line 27 and `features/guest-site/search-bar.tsx` line 251.
- **Status:** Confirmed
- **Problem:** Each place decides alone that a missing `guests` means 2. If one changes, the search bar, the results and the price box can quote different stays for the same URL.
- **How to fix it:**
  1. Export `export const defaultGuests = 2;` from `features/guest-site/search.ts`, next to `defaultTheme`.
  2. Use it in the four places.
- **Solution:**

  Before:
  ```ts
  const guests = search.guests ?? 2;
  ```
  After:
  ```ts
  const guests = search.guests ?? defaultGuests;
  ```

### L-4 — Sample code that nothing reads any more

- **Category:** Readability (dead code)
- **Location:** `frontend/features/rooms/sample-data.ts` lines 505-515 (`listRoomTypes`), the `Review` type (lines 70-80), and the `rating` and `reviews` fields of every sample room type (34 lines)
- **Status:** Confirmed
- **Problem:** After Part 5 only `getBranch`, `getTheme`, `getRoomType` and `getRoomsLeft` are imported (by `app/book`, `app/book/payment`, `app/history/[token]` and `features/booking/stay.ts`). A search for `listRoomTypes` finds no caller of the sample one. The review text is never rendered. It makes the file longer and can mislead a reader into thinking the homepage still uses it.
- **How to fix it:**
  1. Delete the sample `listRoomTypes`.
  2. Delete `Review`, `rating` and `reviews`, and the 34 data lines. Phase 5 will read reviews from its own API.
- **Solution:**

  Before:
  ```ts
  /** Room types matching every filter given. `guests` keeps types that sleep at least that many. */
  export function listRoomTypes( /* ... */ ): RoomType[] { /* ... */ }
  ```
  After: remove the whole function.

### L-5 — A redundant condition and an over-long comment in the price box

- **Category:** Readability
- **Location:** `frontend/features/rooms/stay-rail.tsx` lines 21 and 94
- **Status:** Confirmed
- **Problem:** Line 94 reads `hasDates && search.checkIn && search.checkOut && quote &&`. `hasDates` adds nothing, because the two date checks already cover it. The doc comment on line 21 is one 130-character line, past the width the rest of the file keeps.
- **How to fix it:**
  1. Drop `hasDates &&` from line 94 and keep `hasDates` only for the "Change dates" label.
  2. Wrap the comment on line 21.
- **Solution:**

  Before:
  ```tsx
  {hasDates && search.checkIn && search.checkOut && quote && (
  ```
  After:
  ```tsx
  {quote && search.checkIn && search.checkOut && (
  ```

## Top Priorities
1. M-1 — one price source: `/book` should read the server's quote before staff can change tax rules.
2. L-1 — encode the room id inside `api.ts`, so a future caller cannot change the backend path.
3. L-2 — the full room type list on every page view, to settle when the catalog grows.
