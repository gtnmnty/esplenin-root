# Review, feature/staff-accounts-pages, 2026-12-31

**Reviewed by**: sonnet (author on opus; a different model, both Claude)
**Scope**: 17 files (10 modified, 7 new), uncommitted in `frontend/` on top of `main`
**Verdict**: Approve with nits

## Summary
Part 3 of spec 12 connects the "Staff" and "Users" pages to the staff account API and adds the invite, edit, resend, suspend, reactivate and deactivate dialogs. I checked the values sent against the backend DTOs and service, the late-answer paths (double submit, Back while a request runs, ended session, changed account), branch scoping, what reaches a URL, and the callers of the changed shared code, and found no blocker or major defect. The findings below are wrong or missing texts in unusual cases, one message that can disappear, and leftovers. `tsc --noEmit` and `eslint features e2e` pass. `pnpm build`, `./mvnw verify` and the browser specs were not run.

## Minor
- 🟡 `frontend/features/manager/sections/staff-dialogs.tsx:539` with `frontend/messages/en/booking.json:363`, the Deactivate dialog always says "If this person may return, suspend the account instead". Suspend works on Active accounts only, so for a Pending account the advice cannot be followed (open the menu of a Pending person: Resend and Deactivate only), and a Suspended account already is suspended. The text follows the words of AC-23. Fix: show that sentence only when `row.status === "ACTIVE"`.
- 🟡 `frontend/features/manager/sections/staff-dialogs.tsx:116` and `:126`, every staff message has `action: "account"`, so any later success for the same person removes a warning about a different action (`desk-context.tsx` keeps a failure only when the action differs). Trigger: Suspend gets no answer, close the dialog, then save a new phone number. "The change may have been saved" disappears, although nothing settled it. Fix: carry the kind in the action (or in `ref`), so that only the same kind of action replaces the warning.
- 🟡 `frontend/messages/en/booking.json:380`, after an invitation whose answer was lost, pressing "Send invitation" again gets `EMAIL_ALREADY_USED`: "Use another address. An earlier try got no answer and may have been saved, so check the list first." The address is taken by the invitation just made, so "Use another address" invites a second account. Fix: when `unsure` is set on an invitation, leave that sentence out.
- 🟡 `frontend/messages/en/booking.json:332` and `:358`, two texts say more than is true. `roleNote` shows for a Suspended account too and says the person is signed out and signs in again with the same password, but they cannot sign in until reactivated. The Reactivate note says they can sign in again with the same password, but a running sign-in lock stays (AC-16). Fix: word `roleNote` without the promise to sign in for Suspended; optionally mention the lock.
- 🟡 `context/progress-tracker.md:11`, the tracker still says that Part 3 "is next" (AC-25 asks for it to be updated).

## Can be deleted
- `frontend/messages/en/booking.json:384` (the `invite` branch of `NOT_FOUND`) and `frontend/features/manager/sections/staff-dialogs.tsx:141` (`&& kind !== "invite"`): `POST /staff/employees` cannot answer 404. An unknown or closed branch gives 400 (`branches.isActive` returns false). `frontend/e2e/staff-accounts.spec.ts:264` tests an answer the server does not give.
- `frontend/e2e/staff-accounts-person.spec.ts:79`, the comment "BUG (low): ... Save does nothing" describes a bug that is fixed (`emailLocked ? z.string()`).
- `frontend/e2e/staff-accounts.spec.ts:79-83`, "Another branch starts its own list" uses `page.goto`, a full load, so it cannot fail if the `key` on `StaffSection` is removed. `staff-accounts-list.spec.ts` already tests this properly with `pushState`.

## Unplanned
Nothing that matters.

## Acceptance criteria
| AC | Verdict |
| --- | --- |
| AC-21 | Met (read in the code): real data, no "Sample data" label, role filter and branch on "Users", branch page filtered and filled in |
| AC-22 | Met: actions follow the status as the server does; the own row has them off with the reason |
| AC-23 | Met, with the Pending wording above |
| AC-24 | Met: each reachable refusal has a text and keeps the typed values; the cooldown says when; a lost invitation says to check the list |
| AC-25 | Partial: type check and lint pass; tracker not updated; build, `./mvnw verify` and specs not run here |

## Security
S1 holds: the server decides reach; a Manager sends no branch in the search and `null` in an invitation (`staff-dialogs.tsx:349`). S9 holds: names, emails and search text travel in POST bodies only (`staff-api.ts:40-61`), and the query keys carry the employee id. S4 holds: every change goes through `api()` with the CSRF token. S5, S7, S8, S10, S12, S13 not touched.

**Safe because**: the server checks reach, status and the seen values again under a row lock, so a stale or wrong page cannot save anything the server would not allow (read in the code, not proven by a run).

## Strengths
- One request at a time, held by a ref; the dialog cannot be closed while it runs, and an answer that arrives after Back goes to the message box.
- "Nothing was saved" is not said after a lost answer.
- An edit sends the values the manager saw, and after `ACCOUNT_CHANGED` keeps what was typed.
- The shared changes (`pagedTable`, exported `post` and `pageOf`, the new message action) leave their old callers as they were.

## Test coverage
Good. Four specs cover AC-21 to AC-24, including lost answers, late answers, changed accounts, double submit and phone width. They were read, not run. The `test-results/.last-run.json` in the working copy shows two failures from an older version of `staff-accounts.spec.ts`, so run the current specs once before merge. `test-cases.md` already marks the new cases PASSING.
