# Review: Spec 13 Part 3, the Approvals page and goodwill (frontend), 2027-01-01

Reviewed by Opus, written by Sonnet (the level of a builder; different models, both Claude). 31 files, `origin/main...d40d21e`.
Verdict: CHANGES

No wrong amount was found, and no decision that the server would carry out twice. Two Majors: after a lost answer the Enter key still sends a goodwill request, and no test ever lets such a request succeed. The app and the test suite were not run, as the brief asked. All paths are in `frontend/`, except the Java ones.

## Major · Enter sends a goodwill request again after a lost answer, without a fresh read · features/front-desk/dialogs/action-dialog.tsx:748

What happens:

1. A receptionist opens "Goodwill refund", types 50 and a reason, and sends. The answer is lost, and the reload of the booking fails too.
2. The dialog hides its send button (`unread`, line 627), as AC-32 asks. The fields stay on show, which is new for this action (line 804).
3. The cursor goes back into "Amount" and Enter is pressed. A form with one text field and no submit button is still submitted by the browser. `onSubmit` clears the failure, and `send` (line 496) checks only `running` and `booking`, not `canSend`.

The request goes out a second time without a fresh read. The server refuses it while the first one is open. If somebody decided the first one meanwhile, a second gift of the same amount is waiting for approval. With an invalid amount nothing is sent, but the failure is cleared, so `unread` is false and the button comes back without a fresh read. The same Enter also sends, and wipes the explanation, when the dialog says that a request is waiting, that nothing can be given, or that the booking is closed.
PROOF: a page with the same shape of form (one `input`, one `textarea`, no submit button), focus in the input, Enter → `webkit submits without a submit button: 1`, the same in Edge and Chrome. That `send` has no other check was read in the code. The dialog itself was not run.
Fix: in `onSubmit`, when `canSend` is false, call `event.preventDefault()` and return before the failure is cleared. Add a test that presses Enter in "Amount" in the state of `e2e/desk-approvals.spec.ts:457`.
Cause tag: hidden-button-is-no-guard

## Major · No test lets a goodwill request succeed · e2e/desk-approvals.spec.ts:90

What happens: the mock answers every goodwill request with a refusal, no answer, or status 500. Its comment promises the booking "with the new request on it", and the next line sends 500. So nothing checks that the dialog closes, that the message names the right amount (`done.goodwill`), that the booking then lists the request, or that "Goodwill refund" goes off with "already waiting". A mistake in the amount of the message, or in reading the answer, would pass all tests. This is the main path of AC-30.
PROOF: `grep -rn "goodwill-refund\|done.goodwill\|goodwill refund of" e2e` → two lines, `e2e/desk-approvals.spec.ts:69` (the mock) and `:407` (the refusal `GOODWILL_TOO_LARGE`).
Fix: let the mock answer with the booking and the new request, and check the message, the list and the button. The verifier may be adding this now.
Cause tag: untested-rule

## Judged, no finding

- **`decide`.** Of two clicks, the second stops at `running`, which is set in the same step as the first send. After a lost answer with a failed reload both buttons go, and "Try again" reads first. There is no form, so Enter does nothing. A dialog opened again waits for a new load (`cachedAt`). A request decided by someone else shows its status and no buttons. After any refusal with a known code and a failed reload the buttons stay, but then nothing was changed, and the server refuses a closed request.
- **Stuck on "sending".** It always ends: 90 seconds for the decision, then 30 for the reload. A failed or paused reload does not hold it. See the Minor about the reload.
- **`billMinor - goodwillMinor` on `/manage`.** It cannot go below 0. `ManageBookingService.read` (line 211) sends `Math.min(goodwill, bill)`, and staff details and the check-out preview do the same. So no extra limit is needed here.
- **Error texts.** Every code of the spec's table and every `Problem` has a text (checked by a script). An unknown code reads as "nothing was changed" below status 500 and as "no clear answer" from 500. An unknown `problem` has its own text.
- **Zod against the records.** All nullable fields are nullable, and `targetRoom` may be null as the backend sends it today. `roomChange` and `targetRoom.id` of Part 2 are dropped without harm. An older backend without `goodwillMinor` would break `/manage` and the booking details, but the backend on `main` has all new fields, and the rule is backend first.
- **Notices.** Both kinds have a text for approved and rejected. Missing params read "Request decided". A missing amount is left out.
- **Branch and person.** The branch is part of the list's key and remounts the section, and the employee is part of every key. The link of a Super Admin picks the booking's branch first.
- **Guests.** `/manage` gets one number, `goodwillMinor`, and never a reason, remarks or a name.
- **The two `look` lines.** `features/front-desk/sections/actions.ts:69` is the words "for now" in a comment. The pattern in `e2e/desk-approvals.spec.ts:10` is built from the test's own fixed numbers. Both are fine.
- **Changed tests.** The deleted "a Supervisor cannot decide their own request" used sample data; AC-29 checks the same for both blocks, with the reason. "Sections on sample data say so" lost the two Approvals pages, and AC-28 now checks that the label is gone. The table test keeps its Approvals pages, with longer texts. Nothing was loosened.

## Unplanned

Nothing that matters.

## Can be deleted

- `features/front-desk/dialogs/booking-requests.tsx:51`: the same date format as `useWhen` in `features/supervisor/sections/approvals.tsx:126`, and lines 101 to 107 repeat `useWhat`. Share them.

## Minor

- `features/supervisor/sections/approvals.tsx:402`: "Approve" in a row opens a dialog with only that button. When the request has a `problem`, the text says "You can still reject it", but there is no Reject button. The person has to close it and start from the row. Show Reject too when approving is off.
- `features/supervisor/sections/approvals.tsx:367`: for a room type change the `problem` is never shown, only "not available yet". The Part 2 backend already sends `ROOM_TAKEN` and others. Part 4 must change this line.
- `features/supervisor/sections/approvals.tsx:506`: after `GOODWILL_TOO_LARGE`, `OWN_REQUEST` or `NEEDS_MANAGER` the same explanation shows twice, once as the refusal and once as the reason. `action-dialog.tsx` leaves the second one out.
- `features/supervisor/sections/approvals.tsx:392`: after a refusal the dialog stays on "sending" and cannot be closed until every staff query on the page has loaded, up to 30 seconds. `action-dialog.tsx` has a "reloading" state that can be closed.
- `features/front-desk/dialogs/booking-panel.tsx:160`: after a successful withdrawal the reload is not awaited, and unlike "Refund again" no new booking is stored. "Withdraw" is on again until the reload is done, or for as long as it fails. Another click answers "Someone decided or withdrew this request already". Await the reload here. The test at `e2e/desk-approvals.spec.ts:508` does not check that the button goes.
- `features/supervisor/sections/approvals.tsx:129`: dates have no year, and decided requests stay in this list for good. The staff list shows the year.
- `features/booking/manage-view.tsx:277`: a goodwill card refund that fails before check-out is not mentioned to the guest. Bill 300, goodwill 50, paid 300, left to pay 0, and no word about the 50 that the email promised. The rule is older than this change (before check-out, money above the bill need not be a failed refund), and the amount goes back at check-out at the latest. The owner should decide if the page says something.
- `e2e/desk-approvals.spec.ts:118`: the mock always answers page 0 with all rows, so the pager, and the step back when the last page empties, have no test.
- `e2e/manage-bill.spec.ts:578`: the title says that the sums add up, but the rows alone do not: what closes the gap is the line "500.00 is being refunded", which the test does not check.

## Security

- S1 `features/front-desk/sections/actions.ts:72` and `features/supervisor/sections/approvals.tsx:364` only switch buttons off; role, branch and requester are checked by the server. Holds.
- S2 not touched.
- S3 `features/front-desk/desk-api.ts:74` holds: answers are parsed; text from staff is shown as text.
- S4 `features/front-desk/desk-api.ts:170` and `:177` hold: every new POST goes through `api`, which sets `X-XSRF-TOKEN`; the tests check it on all four. The `?approval=` id is encoded before it goes into a path.
- S5 `features/front-desk/dialogs/action-dialog.tsx:403` holds: only the amount asked for is sent, in whole minor units; all other amounts come from the server. Sending twice: see the first Major.
- S6 holds on the server (Part 1 review).
- S7, S8 not touched.
- S9 `features/booking/manage-api.ts:48` holds: the guest gets the amount only.
- S10 `features/front-desk/desk-api.ts:147` holds: pages of 20.
- S11, S12, S13 not touched. No new package, no edit in `components/ui/`.

SAFE BECAUSE: the server decides each request once, under the lock of the reservation, and never sends goodwill above the bill (read in the code). The page can offer a button too often, but it cannot move money twice.

## After the fixes

Reviewed by Opus on `d40d21e..599298f` (9 files), only what changed. Verdict: APPROVE. No Blocker, no Major, five new Minors. The app and the browser tests were not run here.

Closed:

- **Major, Enter sends again.** `onSubmit` in `features/front-desk/dialogs/action-dialog.tsx:750` stops on `canSend`, the same value that shows the button at line 711. So Enter works where the button is offered, and nowhere else. This dialog has one form and no other way to send. The change dialog and the new booking dialog have their own forms, with their own checks. Two tests press Enter: for goodwill and for "Record refund".
- **Major, no test lets a goodwill request succeed.** The mock saves it, and the test checks the message, the list, the button and the amount that was sent.
- **Minors:** "Approve" in a row offers "Reject" too. An explanation shows once. The dialog closes while it reloads. "Withdraw" goes at once. Dates have a year. The date and the amount or room have one shared helper. The list's pages have a test.

Still open:

- `features/supervisor/sections/approvals.tsx:360`: the `problem` of a room type change is not shown. This belongs to Part 4.
- `features/booking/manage-view.tsx:277`: a failed goodwill card refund before check-out is not mentioned to the guest. The owner decides.
- `e2e/manage-bill.spec.ts:578`: the test does not check the line that closes the sum. Not changed in these commits.

New, all Minor:

- `features/front-desk/dialogs/booking-panel.tsx:133`: after a withdrawal the whole booking from the moment of the click is written back, not only the request. A refresh that came in meanwhile is undone. If the reload then fails, an old balance stays on show beside "could not refresh". A dialog opened while the withdrawal runs also takes it for a new load. Shown with the query library in a small script: balance 0 before the answer, 300 after it, and it counts as a newer load. Fix: change only the request in the booking that is in the cache now (`setQueryData` with a function), and keep its `updatedAt`.
- `features/supervisor/sections/approvals.tsx:439`: closing during the reload gives the focus to the row's button. If the reload then takes the row away, as after "Someone decided this already", the focus is lost. Fix: while `reloading`, give the focus to `staff-main`.
- `features/supervisor/sections/approvals.tsx:404`: while it reloads, both buttons are off and no text says why. This lasts up to 30 seconds when another list hangs. Fix: a short "loading again" text that both buttons name in `aria-describedby`.
- `features/supervisor/sections/approvals.tsx:86`: `close` does not check which dialog it closes. With browser Forward to an older `?approval=` link while another decision is being sent, the late success closes the dialog of the other request. Nothing is decided by it. Older than these fixes. Fix: compare `seq`, as `use-action-dialog.tsx` does.
- `e2e/desk-approvals.spec.ts:802`: the test "decides nothing" checks the off buttons in only one of its two cases, and never presses one. No test checks that the focus goes to the explanation on this page, and that code was changed. Fix: check and press the buttons in both cases, and add `toBeFocused` on the group "Problem".

Checked, no finding:

- **The state "withdrawn"** is written only after the server said yes. The server decides under the lock of the booking, so a decision that wins makes the withdrawal fail, and nothing is written.
- **Old data.** No decision goes out while the reload runs: `running` is held until it ends. A dialog opened again waits for a new load. After a refusal with a known code and a failed reload the buttons come back on the old data. The server changed nothing then, and checks again. So the comment at `features/supervisor/sections/approvals.tsx:322` promises a little too much.
- **Late failures.** After the dialog was closed they touch only its own state.
- **Focus and descriptions.** The focus moves to the explanation at once, and after a withdrawal to the result. Every id in `aria-describedby` is on the page in all cases of `blocked`, `approveOff` and `said`.
- **Tests.** None was deleted, skipped or loosened. The changed lines follow the new text, the real pages and the order of two alerts.

## After this review

Written by the session that ran the build, not by the reviewer. The line numbers above are those of `599298f`.

- `eee3a04` fixes the Minors on the withdrawal, the focus, the missing reason and the "decides nothing" test. Each new or changed test failed without its fix. Nobody reviewed this commit again.
- `fc625a2`, `a0643d6` and `62eaf37` change tests only.
- The Minor on `close` waits for Part 4, with the `problem` of a room type change.
