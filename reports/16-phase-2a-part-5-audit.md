# Audit Report — Phase 2a Part 5

Audited folder: frontend (branch `feature/23-desk-pages`, uncommitted, against `origin/main`)
Date: 2026-12-27
Files reviewed: 37 (31 changed or deleted, 6 new), plus the shared code they call and the backend contract on `origin/main`
Status: all ten fixed on the same day. The review found L-6 still open for closed branches; that is fixed too. M-2 was tried in Chrome, not in Safari or Firefox. The text below describes the code before the fixes.

## Summary

| Severity | Count |
| --- | --- |
| Critical | 0 |
| High | 0 |
| Medium | 3 |
| Low | 7 |
| **Total** | 10 |

## Critical
None found

## High
None found

## Medium

### M-1 — A failed background refresh leaves old bookings on screen with no sign

- **Category:** Functionality
- **Location:** `features/front-desk/desk-api.ts` lines 149-176. It shows in `features/front-desk/sections/common.tsx` line 84, `features/front-desk/sections/overview.tsx` lines 28-37, `features/front-desk/sections/notifications.tsx` lines 82-84 and `features/front-desk/dialogs/booking-panel.tsx` lines 62-73
- **Status:** Confirmed
- **Problem:** Every view checks `data` before `error`, so an error after the first good answer is never shown. If the API or network fails, or an answer stops matching the schema, the queue, counts, "Today · {date}", balances and open booking stay as they were, possibly for hours. AC-29 asks for working error states, and only the first load has one. The comment at line 152 records this as a shortcut, but the spec does not accept it. Part 6 will let staff act on these rows.
- **How to fix it:**
  1. Keep the old rows, and add a visible note when a refresh failed. React Query already gives `isRefetchError` (error with data present).
  2. Show the note in the booking lists, summary, notice list and panel. Remove the `shortcut` comment.
  3. Add a test: load, set `desk.fail`, advance the clock 61 s, then expect both the rows and the note.
- **Solution:**

  Before (`common.tsx`):
  ```tsx
  return {
      rows: data?.items ?? [],
  ```
  After:
  ```tsx
  return {
      stale: query.isRefetchError,
      rows: data?.items ?? [],
  ```
  In `ui.tsx`, using the existing `Note`:
  ```tsx
  /** The last refresh failed: what is on screen may be old. */
  export function RefreshFailed() {
      const t = useTranslations("FrontDesk");
      return <Note tone="warn" role="alert">{t("refreshFailed")}</Note>;
  }
  ```
  In `PendingQueue` (same in `ReservationsSection`):
  ```tsx
  const { stale, ...list } = useBookingList({ status: "PENDING" }, page, setPage);
  // above <DataTable>
  {stale && <RefreshFailed />}
  ```
  Overview, notice list and panel: `{summary.isRefetchError && <RefreshFailed />}` and `{query.isRefetchError && <RefreshFailed />}`. Add the `FrontDesk.refreshFailed` message.

### M-2 — Back after "Log out" can bring real guest data back

- **Category:** Data leak
- **Location:** `features/staff/staff-shell.tsx` lines 51-78 (no `pageshow` handling) and lines 86-90 (`pushState` per section); `features/auth/use-sign-out.ts` lines 8-12 (unchanged code)
- **Status:** Unconfirmed — not run in a browser. I could not verify that the production staff pages are eligible for the browser's back/forward cache.
- **Problem:** Sign-out clears the query cache and calls `location.replace("/staff/login")`. That replaces only the current history entry. Each section visited added another entry for the old document. On Back, the browser can restore that document whole, without going through `proxy.ts`. The rendered names, emails and phone numbers would then be visible to the next person at a shared desk computer. The cache is empty at that point, so the focus refresh finds nothing to refetch. The first request that could end the session comes from the 60 s timer. Until this part these pages held only sample data. The guest pages already handle `event.persisted` (`features/booking/manage-view.tsx` lines 111-120).
- **How to fix it:**
  1. Reload the page when it is restored from that cache. `proxy.ts` then sends a signed-out person to sign in.
  2. Add a test that dispatches `pageshow` with `persisted: true`, as `e2e/manage-session-pages.spec.ts` does.
- **Solution:**

  After (in `GuardedShell`, next to the existing effect):
  ```tsx
  // Back after signing out can restore this page whole, with the last person's data on it.
  useEffect(() => {
      function onShow(event: PageTransitionEvent) {
          if (event.persisted) window.location.reload();
      }
      window.addEventListener("pageshow", onShow);
      return () => window.removeEventListener("pageshow", onShow);
  }, []);
  ```

### M-3 — "Refund again" can look dead: its message appears out of view

- **Category:** Functionality
- **Location:** `features/front-desk/dialogs/booking-panel.tsx` lines 31, 45-65 and 139-143; scroll area in `components/shared/modal.tsx` lines 110-117
- **Status:** Confirmed from the layout code; not measured in a browser
- **Problem:** The "not available yet" notice is the first item of the panel's scrolling body, and "Refund again" is near its end. On a phone or a short laptop screen, the user has scrolled down, presses the button and sees nothing. The footer actions have the same problem once the body is scrolled. `notice` is also never reset. After the first press, later presses change nothing and are not announced. Closing and reopening the same booking shows the message at once, because the panel's key is unchanged. Playwright's `toBeVisible` ignores the scroll position, so the test at `e2e/desk-pages.spec.ts` lines 42-43 passes anyway.
- **How to fix it:**
  1. Move the notice into the footer, which is always visible.
  2. Reset it when the panel closes.
  3. In the test, use `toBeInViewport()` at a small height.
- **Solution:**

  Before:
  ```tsx
  onOpenChange={onOpenChange}
  ...
  footer={
      actions.length > 0 ? (
  ...
  <NotAvailableNotice show={notice} />
  <Booking booking={booking} onRefundAgain={() => setNotice(true)} />
  ```
  After:
  ```tsx
  onOpenChange={(next) => {
      if (!next) setNotice(false);
      onOpenChange(next);
  }}
  ...
  footer={
      <>
          <NotAvailableNotice show={notice} className="[&:not(:empty)]:min-w-full" />
          {actions.length > 0 ? ( /* unchanged */ ) : ( /* unchanged */ )}
      </>
  }
  ...
  <Booking booking={booking} onRefundAgain={() => setNotice(true)} />
  ```

## Low

### L-1 — A booking left open when the session ends opens again for the next person

- **Category:** Data leak
- **Location:** `features/front-desk/desk-context.tsx` lines 49-51, 60, 67 and 75-82
- **Status:** Unconfirmed — follows from the code and the Next.js guide; not run in a browser
- **Problem:** The open booking lives in `FrontDeskProvider`, above the session guard in `StaffShell`. After a 401 the guard hides the sections, but `me.data` keeps its old value, so the panel stays open until the route changes. The app has `cacheComponents: true`, so Next.js keeps the hidden page's state (`node_modules/next/dist/docs/01-app/02-guides/preserving-ui-state.md`). If a colleague with the same role and branch then signs in on that tab, the panel opens by itself on the former person's booking. Low, because the data is fetched again under the new person's own rights.
- **How to fix it:**
  1. Remember who opened the booking, and show the panel only to that person.
- **Solution:**

  ```tsx
  const [booking, setBooking] = useState<{
      id: string;
      branchId: string | null;
      employeeId: string | undefined;
      open: boolean;
  }>();
  // ...
  openBooking: (id) => setBooking({ id, branchId, employeeId: me?.id, open: true }),
  // ...
  {booking && booking.branchId === branchId && booking.employeeId === me?.id && (
  ```

### L-2 — The bell says "none new" when the count did not load

- **Category:** Functionality
- **Location:** `features/front-desk/sections/notifications.tsx` lines 30, 154-162 and 174-181
- **Status:** Confirmed
- **Problem:** `useUnreadCount() ?? 0` treats "loading" and "failed" as zero. Screen readers hear "Notifications, none new", and sighted users see no badge, although the count is unknown. "Mark all as read" is also disabled then, even when the list below it shows unread notices.
- **How to fix it:**
  1. Give the bell a neutral label while the count is unknown.
  2. Disable "Mark all as read" only when the count is known to be 0.
- **Solution:**

  ```tsx
  const unread = useUnreadCount();
  // trigger
  aria-label={unread === undefined ? t("title") : t("bell", { count: unread })}
  // badge
  {unread !== undefined && unread > 0 && (
  // MarkAllRead
  disabled={unread === 0 || markRead.isPending}
  ```

### L-3 — An empty page with a higher total crashes the page

- **Category:** Functionality
- **Location:** `features/front-desk/sections/common.tsx` lines 78-81
- **Status:** Confirmed by reading; needs a rare race on the server
- **Problem:** The hook calls `setPage` during render when a later page is empty. The target comes from `totalItems`, and the server reads the rows and the total in two queries. If a booking arrives between them, page index 1 can be empty with `totalItems: 21`. The target is then page 1 again. The state never changes the condition, so React throws "Too many re-renders" and the page goes down.
- **How to fix it:**
  1. Always go back at least one page.
- **Solution:**

  Before:
  ```tsx
  setPage(Math.max(0, Math.ceil(data.totalItems / data.size) - 1));
  ```
  After:
  ```tsx
  // At least one page back: the total can be newer than the rows.
  setPage(Math.max(0, Math.min(page, Math.ceil(data.totalItems / data.size)) - 1));
  ```

### L-4 — Invented counts sit in the sidebar next to real ones, without a label

- **Category:** Functionality
- **Location:** `features/supervisor/sections/index.tsx` line 35 (`count: data.approvals.length`); `features/manager/sections/index.tsx` lines 37 and 46
- **Status:** Confirmed
- **Problem:** "Approvals" shows a sample count in the same badge as the real "Pending queue" and "Notifications" counts, on every section. The "Sample data" label appears only after opening the section. Decision 3 says real and invented data must not look the same on one page.
- **How to fix it:**
  1. Remove `count` from both "Approvals" items until the approvals API exists.
  2. Remove the then unused `pending` constant in the manager file.

### L-5 — "Sample data" is shown twice on three sections

- **Category:** Readability
- **Location:** `features/manager/sections/dashboard.tsx` line 103, `features/manager/sections/reports.tsx` line 108, `features/admin/sections/dashboard.tsx` line 54; hidden by `.first()` in `e2e/desk-pages.spec.ts` lines 336, 343, 350 and 353
- **Status:** Confirmed
- **Problem:** The chart cards already had the description "Sample data" (`dash.sample`), and the new section label repeats it.
- **How to fix it:**
  1. Remove `description={t("dash.sample")}` from the three cards.
  2. Remove both `dash.sample` messages (`messages/en/booking.json` lines 137 and 483).
  3. Replace `.first()` in the test with `toHaveCount(1)`.

### L-6 — A Super Admin can see another branch's booking under the selected branch's name

- **Category:** Functionality
- **Location:** `features/front-desk/dialogs/booking-panel.tsx` lines 89-107; `features/front-desk/desk-context.tsx` lines 67 and 74-75
- **Status:** Confirmed
- **Problem:** Super Admin notices cover all branches. With "Esplenin Lisbon" selected, a failed-refund notice can open a Kyoto booking. The panel names no branch, so it reads as a Lisbon booking. The comment "it never shows the former branch's booking" covers only switching branches. This matters more once Part 6 adds actions to the panel.
- **How to fix it:**
  1. The schema already accepts `branchId`, but the details answer on backend `main` does not send it. Once it does, look the name up in the branch list (`getBranches`) and add it to the facts for a Super Admin.
  2. Until then, leave the branch out rather than guess it.

### L-7 — Tests that would pass with broken code

- **Category:** Maintainability
- **Location:** `e2e/desk-pages.spec.ts` lines 20-59, 100-134 and 217-233
- **Status:** Confirmed
- **Problem:** Several promised behaviors are not checked:
  - The test named "loading, empty and error states" never checks a loading state.
  - AC-30 "Pending and Arrivals only" is not checked. A third KPI card would pass, and the Arrivals number (4) is never read.
  - No test signs in as a second employee in the same tab. Removing the employee from the query key would pass.
  - No test covers a page that becomes empty (L-3).
- **How to fix it:**
  1. Hold one search answer, and expect the "Loading…" status before releasing it.
  2. Count the KPI labels on the overview, and check the Arrivals value.
  3. End the session, sign in as another employee without a reload, and expect none of the first person's rows or open panel.
  4. Go to page 2, reduce `desk.rows` to 5, advance the clock, and expect page 1.

## Top Priorities
1. M-1 — staff can work from an old queue without knowing it, and Part 6 adds actions to those rows
2. M-2 — possible guest data after sign-out on a shared computer; check it in a production build
3. M-3 — a visible action that seems to do nothing on small screens
4. L-3 — a one-line fix for a full page crash
5. L-1 — a small fix for one person's open booking appearing to the next
