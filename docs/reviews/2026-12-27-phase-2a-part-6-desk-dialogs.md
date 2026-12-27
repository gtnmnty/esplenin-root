# Review, feature/27-desk-actions, 2026-12-27

**Reviewed by**: Opus 5.6 (author: Sonnet)
**Scope**: 16 files, branch vs `origin/main` (commits `7ae5d5a` and `b79ef78`)
**Verdict**: Approve with nits

## Summary
Phase 2a Part 6 gives Assign, Release, Cancel, No Show and "Refund again" their dialogs, in the row menus, the queue and the details (Spec 06 AC-34 to AC-37 and AC-40). All five criteria are met, and the texts match what the backend does. I found no Blocker and no Major. Eight of the nine audit findings that were to be fixed are fixed; A-3 is fixed in part, because Back followed by Forward still brings the dialog back ready to send. The other new problem is a false refusal that can show for a moment when a dialog opens.

Nothing was run for this review: no build, test, server or screen reader. Every statement comes from reading the code, the tests and the backend.

## Minor

### 🟡 A dialog can open with a refusal that is no longer true, `features/front-desk/dialogs/action-dialog.tsx:88`
**Problem**: The dialog reads the booking from the query cache first and loads it again behind that. A booking that was looked at stays there: the closed details keep it in use, and otherwise it stays for five minutes (the default). While closed it is not refreshed. The refusal is worked out from the cached copy at once, and nothing says that a newer one is on its way.

Failing sequence:
1. Receptionist A opens the details of ES-1001, which is Approved, and closes them.
2. Receptionist B releases its room.
3. A's list refreshes and shows ES-1001 as Pending. A presses "Assign room".
4. The dialog opens with the red alert "A room is already assigned to this reservation." and only a "Close" button. When the load finishes, the alert is replaced by the room list. When it fails, the alert stays, next to "Could not refresh".

**Why it matters**: The text is untrue, contradicts the row that was just pressed, and is read aloud because it is an alert. On a slow connection A closes the dialog and believes it.
**Suggested fix**: While the booking has not been loaded since the dialog opened (`query.isFetchedAfterMount` is false and it is fetching), show the loading state instead of a "status" refusal. Leave the other states alone, so the dialog on top of the details does not flash. Add a test: open and close the details, change the row in the mock, hold the next load, open the dialog, expect no alert.

### 🟡 Back and then Forward reopens a dialog that can send again (rest of A-3), `features/front-desk/dialogs/use-action-dialog.tsx:44`
**Problem**: Another branch only hides the action: `action` keeps its old scope with `open: true`. When the scope matches again, the dialog mounts anew with a new `running` ref, an empty form and the phase "idle". The audit described this in A-3 (second bullet), but the fix covers only the first and third. The details do the same with "Refund again", through `booking` in `desk-context.tsx:117`.

Failing sequence:
1. A Super Admin comes from Kyoto to Lisbon and sends "Cancel reservation" for ES-1001. The answer is slow.
2. They press Back, then Forward. The Cancel dialog is open again and its button is active.
3. They press it. A second request goes out while the first still runs.
4. The first answer closes the dialog, because the number of the action is the same. Or the second is refused first, and the dialog explains the person's own change as somebody else's.

Without any request running, a dialog left open also comes back on its own, with the typed text gone.
**Why it matters**: The server lets only one through, so no money or room is at risk. But one action can now send two requests, and the page shows a dialog nobody asked for. Only a Super Admin can reach it.
**Suggested fix**: Forget the action, and the open booking, when the scope changes, instead of only hiding them. One line each: when the stored scope is not the current one, clear the state during render. Extend `an unknown result is still told after Back has taken the dialog away` with `page.goForward()` and expect no dialog.

### 🟡 The refusal of the room list has no test, `features/front-desk/dialogs/action-dialog.tsx:104`
**Problem**: `conflict` handles a 409 from `GET …/rooms`: an effect that reloads the desk, and a note with the reason (line 263). No test reaches them as the thing that decides. `AC-35: a booking that changed before the dialog loaded its rooms` sounds like it, but there the booking itself loads as Approved, so the rooms are never asked for. Removing the effect and the note leaves the suite green.
**Why it matters**: This is the case where a colleague acts between the two loads. Without the effect, the dialog would say "Check what it says now" above details that stay old for up to a minute.
**Suggested fix**: One test with `desk.refuse` on `/staff/reservations/r1/rooms`: code `BOOKING_CHANGED`, and `change` makes the row Approved. Expect "A room is already assigned to this reservation." soon after.

## Nits
- ⚪ `features/front-desk/dialogs/action-dialog.tsx:187`, a date refusal is left out whenever there is any failure, but only two failures are about the date. After `ROOM_TAKEN` or an unknown result, if midnight passes at the branch, the form disappears and the dialog still says "Choose another one." or "try again", without the reason. Leave the text out only for `CHECK_IN_DATE_PASSED` and `NO_SHOW_TOO_EARLY`.
- ⚪ `messages/en/staff.json`, `done.assign`: Release, Cancel and No Show each say whether the guest gets an email. Assign says nothing, although the first approval sends one (AC-15). A receptionist cannot tell whether to call the guest. Any text must allow for a second assignment, which sends none (AC-19).
- ⚪ `messages/en/staff.json`, `lost`: "ES-1001: That did not work, and nothing was changed." does not name the action, and the dialog that did is gone. Put the action's title in front.
- ⚪ `features/front-desk/dialogs/use-action-dialog.tsx:69`, after Back, a failure is told at once, but a success only when the person returns to that branch, and for the details never. Silence then means "it worked", which nobody can know. Reporting both the same way would settle it.
- ⚪ `features/front-desk/desk-context.tsx:43`, no test covers the rule that a date kept from before a failed refresh is not trusted. The only test without a date has never had one. Removing `isRefetchError` leaves the suite green.
- ⚪ `e2e/desk-actions.spec.ts:756`, the test of the stalled refresh does not check that the cancel is not sent again once the late refresh succeeds. The code is right; one line after `release()` would keep it so.

## The audit's fixes

| Finding | Result | Notes |
| --- | --- | --- |
| A-1 refund amount | Fixed | The sum of the refunds in the answer that the booking did not have when it was sent. The old failed refund is left out. Tested with more money than the page showed, and with none shown |
| A-2 locked on "Sending…" | Fixed | See "`orAborted` in `lib/api.ts`" below |
| A-3 Back during an action | Partly | An answer closes only its own dialog, and a failure is told on the new branch, only to the person who sent it. Both tested. Forward is still open, see the second Minor |
| A-4 details locked after a failure | Fixed | They close once nothing is being sent, and the button stays off until the desk has loaded again |
| A-5 hidden room choice | Fixed | Checked against the list on screen. The error shows, the focus goes to the first room, nothing is sent. The test would fail without the check |
| A-6 own change shown as a refusal | Fixed | The booking is frozen from the press until the answer, and released on failure. Tested for Cancel and Assign |
| A-7 checked-in guest | Left for 2b | Written into Spec 06, "Notes for 2b and 2c" |
| A-8 cash and transfer refunds | Left for 2c | Same place |
| A-9 text of a refused repeat | Fixed | It names all three causes and points to the status |
| A-10 mock of a closed booking | Fixed | Paid amount and payment status stay, the balance is 0, and no refund of 0 is made up |
| A-11 change of person or branch | Fixed | Open dialog, typed note and success text are all checked |

## `orAborted` in `lib/api.ts`
Guests use this function too, so I followed each path:
- **Unhandled rejections**: none. `Promise.race` listens to both sides, so a refresh that fails after the wait ended, and a time limit that ends after the refresh worked, are both handled.
- **Listeners left behind**: one per call that had to refresh, until its signal ends. Every caller makes a new `AbortSignal.timeout` for each request, so it goes within 90 seconds at most.
- **Sending again after the signal ended**: not possible. The wait throws before the second `send`. If the signal ends just after the refresh worked, `fetch` refuses an ended signal without sending.
- **Refresh shared by several calls**: one caller giving up does not end it for the others, and the refresh is never aborted.
- **Guests**: they get the same `TimeoutError` that `fetch` already gave them, and their pages handle it (`payment-form.tsx:55`).

A stalled refresh still holds the session lock, so signing out waits for it. That was so before this change.

## Is the structure justified?
Yes, with little to cut.
- **`use-action-dialog.tsx`**: used twice, by the lists and by the details, each with its own message and focus target. Without it, that focus code would exist twice.
- **`action-state.ts`**: everything in it is used by both the dialog and the details. In `action-dialog.tsx` it would make the details depend on the dialog's file. The split is right.
- **`useGone`**: could go. While something is being sent, the form (by its id) and the details' `doneRef` are always on the page, so their absence says the same. The hook is easier to read, so I would leave it.
- **One dialog for four actions**: 303 lines, but the sending, failing and reloading are shared. Four dialogs would be longer.

## Acceptance criteria

| AC | Result | Where it is decided |
| --- | --- | --- |
| AC-34 | Met | `useBookingActions` feeds the menus, the queue button and the details. `refreshDesk` loads the lists, the counts and the notices again. Tested for all four roles |
| AC-35 | Met | Every 409 has its own text, then the booking is loaded again. The `running` ref stops a second click or Enter. See the second Minor for Back and Forward |
| AC-36 | Met | `refusalOf` with the branch's date. The item stays reachable by keyboard and its reason is its description |
| AC-37 | Met | All texts are in `messages/en/staff.json`. Keyboard use, focus kept inside and focus given back are tested |
| AC-40 | Met | The button follows the server's `canRepeat`, and the answer shows the new refund at once |

## Strengths
- "Nothing was changed" is said only when the server refused. A timeout, a lost connection or an unknown server error says that the result is not known, and loads the booking again.
- The server decides, and the page follows: refund amounts come from its answer, dates from its branch date, and its refusal on a date beats the page's own.
- The focus never gets lost, even when the row that was pressed leaves its list a moment later.
- The mock changes its rows as the server does, so the tests check what staff see after an action and not only the request.

## Test coverage
`e2e/desk-actions.spec.ts` covers the five criteria, double presses, timeouts, a lost connection, an ended session, each refusal, a browser in another timezone, a booking of another branch, and the audit's cases. Most tests would fail if the behavior broke. Not covered: the 409 of the room list, Back followed by Forward, a dialog opened from an old copy of the booking, a date from before a failed refresh, and the late refresh of the last nit. A screen reader and the real backend still need a check by hand.

## Fixed (2026-12-27)
The text above describes the code before these fixes. The check in the real browser found five more points; they are in the second table.

| Finding | Fix | Checked |
| --- | --- | --- |
| Untrue refusal from the cache | A dialog shows loading until the booking has been loaded since it opened. A failed load gives the error state with retry | `desk-actions.spec.ts` |
| Back, then Forward (rest of A-3) | The action and the open booking are forgotten when the branch or the person changes | `desk-actions.spec.ts` |
| Refusal of the room list had no test | A test that fails without the note and without the reload | `desk-actions.spec.ts` |
| Hidden reason after midnight | Only a failure about the date hides the date's reason | `desk-actions.spec.ts` |
| Assign does not mention the email | The dialog says that the guest gets an email the first time a room is assigned for these dates | `desk-actions.spec.ts` |
| Lost failure without the action's name | It names the action | `desk-actions.spec.ts` |
| Success after Back is not told | Left as it is (Low), in the tracker |  |
| Two missing assertions | Added | `desk-actions.spec.ts` |

| Found in the real browser | Fix |
| --- | --- |
| Focus could jump behind an open dialog (Medium) | The watch on the former button stops when another dialog or a booking opens |
| 128 emoji passed the page and were refused by the server | The page counts as the server does, an emoji as two |
| The message at the bottom stayed during other work | It goes when a booking is opened or another action starts |
| Guest name and typed text stayed in the page after the session ended | The dialog and the details are dropped when the session ends |
| Line breaks in a note were lost in the details | They are shown |

At 375 pixels the message at the bottom covered the paging. The page now leaves room for it. All of these passed a second check in the real browser with the real backend (2026-12-27).
