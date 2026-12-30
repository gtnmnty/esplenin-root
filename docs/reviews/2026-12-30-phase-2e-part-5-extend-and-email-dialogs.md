# Review, feature/booking-extend-email-dialogs, 2026-12-30

**Reviewed by**: Claude Sonnet 5.6 (author: another model)
**Scope**: 9 files, one commit (55d9bbb), the tip of feature/booking-extend-email-dialogs
**Verdict**: Approve with nits

## Summary

This adds the desk's "Extend stay" and "Correct email". AC-29 and AC-30 are met, and so are the text and color parts of AC-31. What is sent matches the server's request records, and each refusal the server can send for these two actions has a text. The correction is offered only to a Supervisor or higher and only when the server's flag is set. A second send is stopped by a ref in both dialogs. The findings below are small. The review is by reading the code; no tests, lint or build were run.

## Nits

- ⚪ `features/front-desk/dialogs/action-dialog.tsx:624`, after `CONFIRMATION_NOT_AVAILABLE` two messages show about the same thing: the refusal (`LINKS_ENDED`) and, once the booking has loaded again with `canCorrectEmail: false`, `correctEmailOff`. The resend hides the second one for this reason; `emailFixed` can do the same when `failure?.problem === "LINKS_ENDED"`.
- ⚪ `messages/en/staff.json`, `problem.ROOM_NOT_FREE`: the server also sends `ROOM_TAKEN` when the room is blocked or out of use on an added night. The text then offers only an earlier date. "Transfer room" is another way out and is not named.
- ⚪ `features/front-desk/dialogs/action-dialog.tsx:483`, the correction does not read the booking again before it sends, as the change dialog does, and the server takes no old address. If another desk corrected the address while this dialog was open and the booking did not load again, the later send replaces it without a word.

## Strengths

- An extension leaves out everything about the count of date changes, and a test runs it for a Receptionist at the limit.
- `ROOM_TAKEN` and `STAY_DATES_INVALID` have their own texts for an extension, where the general ones would be wrong.
- An overdue guest gets today as the earliest date in the field, and a past date is left to the server to refuse.
- The tests assert the exact bodies and the preview's query, so a wrong field sent would fail them.

## Test coverage

Both actions, who is offered the correction, the refusals and a booking that closed meanwhile are covered by mocked specs. Not covered: a lost answer and a second send for either new dialog, and keyboard use and a phone screen. The send code is shared with the older dialogs. The mock of the `CONFIRMATION_NOT_AVAILABLE` case leaves `canCorrectEmail` true, so the two messages of the first nit do not appear in it.

## After the review

- First Nit: fixed, with a test.
- Second and third Nit: not changed. The text for a taken room names the common case. Two desks that correct the same address one after the other both leave an audit entry, and the last one holds.
- Test coverage: closed. `desk-extend-edges.spec.ts` and `desk-correct-email-edges.spec.ts` cover lost answers, double sends, the keyboard and the phone width.
- Found by a tester after the review and fixed: a long address was cut off in the messages of the panel and of the resend dialog.
