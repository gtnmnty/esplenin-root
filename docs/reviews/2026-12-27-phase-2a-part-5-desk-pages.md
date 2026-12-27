# Review, feature/23-desk-pages, 2026-12-27

**Reviewed by**: Opus 5.6 (author: Sonnet)
**Scope**: 40 files (34 changed or deleted, 6 new), `frontend` working tree vs `origin/main`, nothing committed
**Verdict**: Approve with nits

## Summary
Phase 2a Part 5 puts the front desk on real data for all four roles: queue, reservations, details, notices, the bell and the Super Admin branch filter (Spec 06 AC-29 to AC-33). All five criteria are met, and the response schemas match the backend of Part 3 field by field. I found no Blocker and no Major. Nine of the ten audit findings are fixed; the fix for L-6 misses closed branches. The audit's concern in L-1, one person's work staying on screen for the next person, also has a second case that is still open: the reservations search text.

Nothing was run for this review: no build, test or server. Every statement comes from reading the code, the tests and the backend branch `feature/27-assign-room`.

## Minor

### 🟡 The search text of one employee stays on screen for the next one, `features/staff/staff-shell.tsx:87`
**Problem**: When the session check returns another employee with the same role, `GuardedShell` renders the same `Shell` again with a new `employee`. Nothing is keyed by the person: `FrontDeskSection` is keyed by branch only (`features/front-desk/sections/index.tsx:85`). The state of `ReservationsSection` (`typed`, `text`, status, dates, page) therefore survives.

Failing sequence:
1. Receptionist A has Reservations open in tab 1 and has searched for a guest's email address.
2. A signs out in tab 2. Tab 1 is hidden, so its refresh timer is paused and it does not notice.
3. Receptionist B of the same branch signs in in tab 2, then switches to tab 1.
4. The focus refresh returns B. The search box still shows the email A typed, and the page runs that search for B.

**Why it matters**: This is the shared desk computer the audit describes in L-1. The rows and the open panel are now protected, but the typed guest name or email is not. The severity is low because B may read the same bookings.
**Suggested fix**: Give `Shell` the employee id as its key in `GuardedShell`. That one line resets every section. The test `another person signing in on the same tab sees nothing of the former one's` already makes this switch; let it start with a filled search box on Reservations and expect it to be empty.

### 🟡 A booking of a closed branch is still shown without its branch, `features/front-desk/dialogs/booking-panel.tsx:40`
**Problem**: The branch name is looked up in `GET /branches`, which returns active branches only (`BranchController.list` calls `listActive`). When the booking's branch is not in that list, the "Branch" line is left out without a word. The same happens when the list failed to load.

Failing sequence:
1. Branch K is closed. One of its card refunds fails, and every Super Admin gets `REFUND_FAILED`.
2. A Super Admin has "Esplenin Lisbon" chosen and opens the booking from the bell.
3. The panel names no branch, so the booking reads as a Lisbon one.

**Why it matters**: This is audit finding L-6 again, in the case where failed refunds are likely. From Part 6 on, the panel also carries actions.
**Suggested fix**: When the details have a `branchId` but the list has no name for it, show the "Branch" line anyway with a neutral text such as "Not in the list of open branches". The current test covers a missing `branchId` only; add one with an unknown id.

### 🟡 The red button that cancels a booking is only called "Cancel", `features/front-desk/sections/actions.ts:14`
**Problem**: The panel's footer shows the row menu's labels. The action that ends a booking is therefore a red "Cancel" in a dialog. In every form of the desk, the same message (`FrontDesk.cancel`, used in `features/front-desk/ui.tsx:183`) is the button that only closes the dialog. The deleted panel said "Cancel reservation", and the footer has no "Close" while a booking has actions.

Failing sequence:
1. A receptionist opens a Pending booking to read it and wants to leave the panel.
2. The footer offers Assign room, Modify, Reschedule and "Cancel". They press "Cancel" to leave.
3. Today they see "not available yet". With Part 6 they start a cancellation, whose form then has "Cancel" as its way out.

**Why it matters**: A cancellation is final and refunds everything. The confirmation of Part 6 limits the damage, but the words should not lead there.
**Suggested fix**: Bring back the "Cancel reservation" message for this action, in the menu and in the panel. One test clicks the menu item named "Cancel" and changes with it.

### 🟡 Two error paths have no test, `features/admin/admin-page.tsx:138` and `features/front-desk/sections/notifications.tsx:98`
**Problem**: No test makes `/branches` fail, so the message and its retry button in the branch filter are unchecked. No test makes "Mark as read" or "Mark all as read" fail, so their message is unchecked too. Removing either block, or the `onRetry` wiring, leaves the suite green.
**Why it matters**: AC-29 asks for working error states, and a Super Admin cannot reach any desk section without the branch list.
**Suggested fix**: Two short tests with `desk.fail`: `/branches` at 500, then retry and expect the options; `/staff/notifications/read-all` at 500, then expect the message and an unchanged count.

## Nits
- ⚪ `e2e/desk-mock.ts:97`, the cookie is called `XSRF-TOKEN`, but the app reads `__Host-XSRF-TOKEN` (`lib/api.ts:1`), as the other specs set it. Every POST in these tests first asks `/auth/csrf`, gets 404 and sends an empty header. Use the real name with `secure: true`, and check the header once on a search.
- ⚪ `features/front-desk/sections/index.tsx:30`, when only the summary fails to refresh, the "Pending queue" count in the sidebar stays old, and only the dashboard says so.
- ⚪ `features/admin/admin-page.tsx:130`, after the branch list failed with a branch in the address, the select keeps saying "Loading…" next to the error message.
- ⚪ `app/staff/front-desk/page.tsx:12`, the comment still says that the page reads `preview` from the address. Only the Supervisor page does now.

## The audit's fixes

| Finding | Result | Notes |
| --- | --- | --- |
| M-1 stale data | Fixed | The note shows in both lists, the dashboard, the notices and the panel. The error stays during the next try and goes when one succeeds. Tested for all five |
| M-2 Back after "Log out" | Fixed | The listener reloads a restored page and `proxy.ts` sends a signed-out person to sign in. The test dispatches the event; a real restore still needs one check by hand in a production build |
| M-3 message out of view | Fixed | It sits in the footer, takes a full row and is reset on close. Tested at 375 × 500. A second press in the same opening is still not announced; that ends with Part 6 |
| L-1 open booking for the next person | Fixed | For the panel. See the first Minor for the search text |
| L-2 bell with an unknown count | Fixed | Neutral label, no badge, "Mark all as read" stays usable |
| L-3 empty page crash | Fixed | The target is always at least one page back, so the state changes and the loop ends. Both cases tested |
| L-4 sample counts in the sidebar | Fixed | Both counts and the unused constant are gone |
| L-5 label shown twice | Fixed | The tests now expect exactly one |
| L-6 branch of the booking | Partly | Works for open branches. See the second Minor |
| L-7 weak tests | Fixed | The loading state, the two KPI cards, a second person and an emptied page are all checked now |

## Acceptance criteria

| AC | Result | Where it is decided |
| --- | --- | --- |
| AC-29 | Met | `useStaffQuery` and `useBookingList`; each view has loading, empty, error and "could not refresh". The first test runs for all four roles |
| AC-30 | Met | `Unavailable` for arrivals, room board and refunds; one shared "not available yet" dialog for actions; the dashboard has two KPI cards and the queue |
| AC-31 | Met | `SampleDataLabel` wraps every Supervisor, Manager and company section, so a new section cannot miss it. All of them are tested |
| AC-32 | Met | `AdminWithBranch` reads `GET /branches`. With "All", no reservation request is sent, and the test checks that |
| AC-33 | Met | The search is a POST with the text in the body and in memory only. A notice with a booking opens it. A notice without one is plain text, because no built section fits it |

## What the deletions removed
Nothing that is still used. No code refers to the deleted files or messages. The Supervisor, Manager and Super Admin sections keep the shared pieces they need, and the sample types moved to `features/supervisor/sample-data.ts`. The removed browser tests are the ones the spec's assumptions name (reschedule, check-in, record payment); the focus test was kept and adapted.

## Can Part 6 add its dialogs without rework?
Yes. The menus and the panel take their actions from one place (`sections/actions.ts`), errors carry the backend's code, and every desk query starts with the same key, so one call can refresh them all. Part 6 has to add these, all small:

1. **A disabled action with a reason (AC-36).** `RowMenuItem` has no field for it, and `useBookingActions` gets only the status. It needs the check-in date and the branch's today.
2. **Today for another branch.** A Super Admin can open a booking of a branch that is not chosen, or with "All". The summary's date is then of the wrong branch or missing. `GET /branches` sends the timezone, but the schema in `desk-api.ts:98` drops it.
3. **The form dialog.** `FormModal` lost `blocked`, `blockedReasonId` and `cancelLabel` in this change, and it has no "sending" state for AC-35. Add back what the dialogs use.
4. **Refund ids.** `id` and `canRepeat` are optional for now. Once the backend of Part 3 is merged, make them required; otherwise "Refund again" can show on a refund that has no id to send.
5. **The date rule for Release.** Since today's change of AC-19, Release ends with the check-in date, as Assign does. Offer both by date, or handle `CHECK_IN_DATE_PASSED`.
6. **The 30 second limit.** A cancel that waits for Stripe can run into it. The result is then unknown, so load the booking again instead of saying it failed.

`PendingQueue` takes the first action as "Assign room", so that order has to stay.

## Strengths
- Queries are keyed by employee and branch, and a held answer of the former branch is tested, so late answers cannot mix people or branches.
- Responses are checked with Zod at the edge. An unknown notice type or a new field does not break the page, and an invalid currency gives the retry state instead of a crash.
- "Today" and all stay dates come from the server's branch date, with a test in a browser timezone far away.
- The search text is checked in the address, the storage and the console, not only in the request.

## Test coverage
`e2e/desk-pages.spec.ts` covers the five criteria for all roles, paging, refresh, a session that ends, a second person, late answers and three screen widths. The assertions check content, not only presence, and most would fail if the behavior broke. Not covered: the two error paths of the fourth Minor, the search text when the person changes, a booking of a closed branch, and the CSRF header. The real back/forward restore of M-2 cannot be shown with a dispatched event.

## Fixed (2026-12-27)
The text above describes the code before these fixes.

| Finding | Fix | Checked |
| --- | --- | --- |
| Search text stays for the next employee | `Shell` has the employee id as its key, so every section starts afresh | `desk-pages.spec.ts`, also in a real browser. Left (Low): a refresh on focus can send the former search once more under the next person's session; the page shows nothing of it |
| Closed branch not named | The name comes from the summary of the booking's own branch, which also answers for a closed one. Without an answer it says "Another branch" | `desk-pages.spec.ts`, also in a real browser |
| "Cancel" that ends a booking | "Cancel reservation" in the menu and in the panel | `desk-pages.spec.ts`, also in a real browser |
| Two error paths without a test | Tests for a failed branch list with retry, and for a failed "Mark as read" and "Mark all as read" | `desk-pages.spec.ts` |
| Cookie name in the mock | `__Host-XSRF-TOKEN` with `secure: true`; the header is checked on "Mark all as read" | `desk-pages.spec.ts` |
| Old count in the sidebar | No count is shown when the summary could not refresh |  |
| Select that keeps saying "Loading" | It says "Chosen branch" once the list has failed | `desk-pages.spec.ts` |
| Comment about `preview` | It names only the section now |  |

After the fixes: 50 of 50 browser tests (`desk-pages`, `staff-pages`, `manager-admin-pages`). Back after "Log out" was tried in Chrome with its back-forward cache on and showed no guest data; Safari and Firefox were not tried. The browser check also found an occasional 403 right after sign-in, fixed in the backend (PR #70).
