# Review, feature/booking-change-dialogs, 2026-12-30

**Reviewed by**: Claude Sonnet 5.6 (author: another model)
**Scope**: 20 files, one commit (d265c90), the tip of feature/booking-change-dialogs
**Verdict**: Approve with nits

## Summary

This adds the desk's Reschedule and Modify dialogs and removes the "not available yet" path for them. AC-25 to AC-28 are met, and so are the text and color parts of AC-31. The refusal codes of Part 1 each have a text, what is sent matches the server's request records, and a second send is stopped by a ref. The two findings below are about what staff see, not about what is saved: the server still compares the amounts. The review is by reading the code; no tests, lint or build were run.

## Minor

### 🟡 A refused preview can show nothing after a refused save, `features/front-desk/dialogs/change-dialog.tsx:411`

**Problem**: The preview's refusal is hidden when it has the same code as the last save's refusal (`previewProblem !== failure?.problem`). `failure` is cleared only on the next submit, not when staff change the dates. Save is refused with `ROOM_UNAVAILABLE`, staff type other dates, and those are full too: there is no summary, no message and no loading state, only a Save button that is off. The old alert stays at the top and is not announced again.
**Why it matters**: Staff can think the old message is stale and that the dialog is stuck. A screen reader user hears nothing about the new dates.
**Suggested fix**: Keep the `proposal` that was sent in `failure`, and hide the preview's note only when `failure.proposal === proposal`. The same value can limit `told` on line 405, which today also silences "amounts changed" for later proposals.

### 🟡 A cached preview is shown, then reported as "amounts changed while this was open", `features/front-desk/dialogs/change-dialog.tsx:172`

**Problem**: The booking waits for a new load (`cachedAt`), the preview does not. Its key is the booking id and the typed stay, and the cache keeps it for 5 minutes after the dialog closes. Staff type a stay, close, take a payment, open again and type the same stay. The old amounts show at once, `ChangeSummary` keeps them as `first`, the new answer differs, and the warning says the amounts changed while this was open. They did not.
**Why it matters**: A false warning about money, and old amounts on screen for the length of one request. Save is off in that time, so nothing wrong is sent.
**Suggested fix**: Use the answer only once it was loaded for this view: `settled && change.isFetchedAfterMount` for `preview` and `previewProblem`.

## Nits

- ⚪ `features/front-desk/dialogs/change-dialog.tsx:446`, the "amounts changed" warning also appears when only `roomReleased` changed, because it compares the whole answer. `first.amounts !== preview.amounts` compares the money only.
- ⚪ `features/front-desk/dialogs/change-dialog.tsx:347`, in Modify the late-guest note says to move the check-in, but a change of the guest count alone is allowed without that.
- ⚪ `features/front-desk/dialogs/change-dialog.tsx:130`, the zod schema reads the DOM with `document.querySelector` to find a half typed date. A ref on the check-out input does the same without a selector.

## Strengths

- Only an answer for the stay that is on screen is shown or sent, and a test holds an older answer back to prove it.
- The booking is read again before the POST, so a stay that another desk moved is not moved back.
- A half typed check-out date is not taken as "keep the number of nights".
- The dialog cannot be closed while the request runs, and a lost answer is reported as unknown, not as failed.
- The `notAvailable` path, its modal, its text and its two tests are gone, with no user left behind.

## Test coverage

Both dialogs, the limit for each role, the refusals, lost answers, double sends, keyboard use and a phone screen are covered by mocked specs. Not covered: the "amounts changed while this was open" note, and a preview refused with the same code as the save before it. The refusals are tested on Modify only; Reschedule uses the same code.

## After the review

- Both Minors: fixed. A refusal of the preview is hidden only for the very stay whose save was refused, and amounts from an earlier visit wait for their new load. `desk-changes-answers.spec.ts` covers both.
- First and second Nit: fixed. The warning compares the money only, and the note on a late guest speaks of the dates only.
- Third Nit: not changed. The selector is one line, and a ref would have to be joined with the one of the form library.
