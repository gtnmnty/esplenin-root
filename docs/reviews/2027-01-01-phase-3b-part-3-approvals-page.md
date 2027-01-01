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
