# Audit Report — Staff accounts, Part 3 (Phase 3a)

Audited folder: `frontend/` (`feature/staff-accounts-pages`, uncommitted changes on top of `main`)
Date: 2026-12-31
Files reviewed: 9 production files (7 changed and 2 new), the texts, and 3 test files. Also the desk helpers, the shared table, menu and dialog, `lib/api.ts`, and the backend service that the pages call.

Findings M-2 and L-3 to L-6 come from the three testers of the same day, after this audit missed them. The same session that wrote this code audited it, by reading and by looking at the pages at 390, 768 and 1440 pixels, before the testers and the review by another model.

L-7 to L-11 come from a second audit after those fixes. It read every changed and new file again in full, with the backend service and its request types, the shared helpers and the four browser specs. A third reading after the fixes found nothing more.

## Summary

| Severity | Count |
| --- | --- |
| Critical | 0 |
| High | 0 |
| Medium | 2 |
| Low | 11 |
| **Total** | 13 |

## Critical

None found

## High

None found

## Medium

### M-1 — A refusal could be missed

- **Category:** Functionality
- **Location:** `features/manager/sections/staff-dialogs.tsx`, `useAccountRequest`
- **Status:** Confirmed. **Fixed** the same day.
- **Problem:** After a refusal the list was loaded again first, and the dialog said the problem after that. The dialog could already be closed in between. Someone who closed it then would believe that the change was saved.
- **How it was fixed:** The problem shows at once, and the list loads in the background. Only for `ACCOUNT_CHANGED` the dialog waits for the new values, and it cannot be closed until they are there.

### M-2 — "Nothing was saved" after a first try that was saved

- **Category:** Functionality
- **Location:** `features/manager/sections/staff-dialogs.tsx`, `useAccountRequest`; `messages/en/booking.json`, `ManagerForms.accountProblem`
- **Status:** Confirmed by a tester with a failing test. **Fixed** the same day.
- **Problem:** The answer to Suspend is lost, but the server saved it. A second press gets `ACCOUNT_CHANGED`, and the dialog said that nothing was saved. The same held for an invitation: the second try says that the email is taken, by the account that the first try made.
- **How it was fixed:** "Nothing was saved" is a sentence of its own. Once a try in this dialog got no answer, the dialog says instead that the earlier try may have been saved, and to check the list first. The dialog also shows the status that the account has now.

## Low

### L-1 — The text about a changed account said more than the page knew

- **Category:** Functionality
- **Location:** `messages/en/booking.json`, `ManagerForms.accountProblem.ACCOUNT_MOVED`
- **Status:** Confirmed. **Fixed** the same day.
- **Problem:** It said that the action does not fit the account any more. The same text shows when the list could not be loaded again, or when a filter hides the person.
- **How it was fixed:** It says that nothing was saved, and to look for the person in the list.

### L-2 — A message pointed at fields that were gone

- **Category:** Functionality
- **Location:** `features/manager/sections/staff-dialogs.tsx`, `useAccountRequest`
- **Status:** Confirmed. **Fixed** the same day.
- **Problem:** Someone who goes Back in the browser while an edit is sent gets the answer in the message box. For a changed account it said "Below is what it says now", which only fits the dialog.
- **How it was fixed:** The message box uses the general text.

### L-3 — The branch field could show one branch and send another

- **Category:** Functionality
- **Location:** `features/manager/sections/staff-dialogs.tsx`, `PersonDialog`
- **Status:** Confirmed by a tester with a failing test. **Fixed** the same day.
- **Problem:** The branch list was slow or failed, and somebody else moved the person to another branch meanwhile. After "This account changed" the field showed "Choose a branch", but Save sent the new branch.
- **How it was fixed:** The field shows the value of the form at all times.

### L-4 — Save did nothing for an unusual email that cannot be changed

- **Category:** Functionality
- **Location:** `features/manager/sections/staff-dialogs.tsx`, `personSchema`
- **Status:** Confirmed by a tester with a failing test. **Fixed** the same day.
- **Problem:** The page checked the email also when its field is off. An address such as `joão@example.test`, which only a direct change of the database can store, stopped every edit without a word.
- **How it was fixed:** An email that cannot be changed is not checked.

### L-5 — An ended session said "Load the page again"

- **Category:** Functionality
- **Location:** `features/manager/sections/staff-dialogs.tsx`, `refusals`
- **Status:** Confirmed by a tester. **Fixed** the same day.
- **Problem:** Until the page goes to sign in, the dialog showed the general text.
- **How it was fixed:** It says that the person is signed out.

### L-6 — "Close this" with no dialog left

- **Category:** Functionality
- **Location:** `messages/en/booking.json`, `ACCOUNT_MOVED` and `NOT_FOUND`
- **Status:** Confirmed by reading. **Fixed** the same day.
- **Problem:** The same texts also show in the message box, after the dialog is gone.
- **How it was fixed:** The texts no longer say it.

### L-7 — "The changes are saved" when nothing had changed

- **Category:** Functionality
- **Location:** `features/manager/sections/staff-dialogs.tsx`, `PersonDialog`
- **Status:** Confirmed with a failing test. **Fixed** the same day.
- **Problem:** Save without a change said "The changes to X are saved". The server saves nothing then, and writes no audit entry.
- **How it was fixed:** The answer is compared with what the dialog had shown. When both are the same, the message says that there was nothing to save.

### L-8 — Two people with the same name had the same button names

- **Category:** Functionality
- **Location:** `features/manager/sections/staff.tsx`, `rowActions`
- **Status:** Confirmed with a failing test. **Fixed** the same day.
- **Problem:** A screen reader read "Edit: Pedro Lima" twice, with nothing to tell the two apart.
- **How it was fixed:** The names of both buttons hold the email too.

### L-9 — The warning about a lost answer did not say which person of that name

- **Category:** Functionality
- **Location:** `messages/en/booking.json`, `ManagerForms.accountLost`
- **Status:** Confirmed by reading. **Fixed** the same day, with a test.
- **Problem:** The warning stays after its dialog is closed and says to check the list. It gave only the name.
- **How it was fixed:** It gives the email too.

### L-10 — A counter that never counted

- **Category:** Maintainability
- **Location:** `features/manager/sections/staff-dialogs.tsx`, `useAccountRequest`
- **Status:** Confirmed by reading. **Fixed** the same day.
- **Problem:** `attempt` was there to announce the same refusal again. Each press of the button already removes the old refusal first, so it was always 1.
- **How it was fixed:** Removed.

### L-11 — A length check that Zod already does

- **Category:** Maintainability
- **Location:** `features/manager/sections/staff-dialogs.tsx`, `statusSchema`
- **Status:** Confirmed in the installed Zod 4.6.7 and by the test with 255 emoji. **Fixed** the same day.
- **Problem:** The reason was counted by hand, to count an emoji as one character. `max()` counts that way itself.
- **How it was fixed:** It uses `max(255)`, as the name does.

## Top Priorities

1. M-2: the page said that nothing was saved after a change that was saved.
2. M-1: a missed refusal looks like a saved change.
