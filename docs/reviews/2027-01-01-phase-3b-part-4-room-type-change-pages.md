# Review: Spec 13 Part 4, room-type change (frontend), 2027-01-01

Reviewed by the auditor agent, built by two frontend agents and joined by the main session. `e69445b..b2ea225`, 12 files. The fixes below came after it (`1e2d019`, `233d7da`, `5314f30`) and had no second review.
Verdict: APPROVE (0 Blocker, 0 Major, 5 Minor)

The code was read, not run. Three testers then used the pages in Chrome against the real backend with throwaway data. All paths are in `frontend/`.

## Minor, all fixed

- **A-1, `features/supervisor/sections/approvals.tsx`:** after `AMOUNTS_CHANGED` and a second press, a second warning said that the amounts had changed, while the confirmed ones were being sent. The amounts now start afresh when the new ones arrive. Its test fails without the fix.
- **A-2, `messages/en/staff.json`:** `PAYMENT_UNAVAILABLE` read "nothing was sent". It now says that the guest has an open online payment and that the request stays open.
- **A-3, both dialogs:** a dearer room uses up a refund that still waits at the desk, and nobody said so. Both dialogs now say not to return it before the decision. Checked on the real backend: the waiting refund is cancelled and counted into the new bill.
- **A-4, `features/front-desk/dialogs/money-fields.tsx`:** the two dialogs had their own copy of the amounts. They share `RoomChangeMoney` now.
- **A-5, `e2e/desk-room-type.spec.ts`:** no test protected against a refused preview that is read again without end. The new test fails without the guard (524 reads instead of 2).

## Found by the testers

| Tester | Cases | Result |
| --- | --- | --- |
| Asking | 10 | all pass |
| Deciding | 11 | all pass |
| Keyboard, phone width, contrast, slow network, sessions | 10 | 8 pass, 2 with small findings |

- Fixed: "Reject" on a row said that approving moves the guest at once. It no longer shows what approving would do.
- Fixed: "The price changed" was also said when a payment had come in. It now says "The amounts changed".
- Fixed: a long reason pushed "Change room type" far away from "Goodwill refund".
- Fixed, older code: on a screen of 320 pixels the buttons under a booking left almost no room for the booking itself. On phones the whole side panel scrolls now, so the buttons come after the booking and do not stay at the bottom. This counts for every side panel.
- Fixed, older code: after a refusal the focus went to the explanation without a visible ring. Every explanation box of the staff dialogs shows it now, for the keyboard only.

After these fixes the whole feature was walked once more on the real backend: asking on a 320 pixel phone, who may decide, approving after a price change, rejecting, withdrawing, goodwill, a guest in house and a room taken meanwhile. All 28 comparisons with the expected amounts and database rows match, with no error in the browser console or the server log.

## Not checked

- A refund to a card above zero, and an open online payment: the throwaway backend has no real Stripe keys.
- `CHECK_IN_DATE_PASSED` and `CHECK_OUT_DATE_REACHED` in the browser with the real backend. Mocked browser tests and backend tests cover them.
- A real screen reader, Firefox, Safari and a real phone.
