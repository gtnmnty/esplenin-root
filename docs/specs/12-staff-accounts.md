# Spec 12 — Staff accounts (Phase 3a)

Status: In Progress
Scope items: 46, 57 (57 comes forward from Phase 4)
Date: 2026-12-31

This is the first of five Phase 3 parts: 3a staff accounts, 3b approvals, 3c disputes and debts, 3d rooms, 3e prices and settings.

## What we are building

Managers and Super Admins run staff accounts in the app. Until now the app could create only the first Super Admin; every other account was added with SQL. They invite people by email, resend an invitation, edit, change role, suspend, reactivate and deactivate. A Super Admin also moves people between branches. The Manager "Staff" page and the Super Admin "Users" page get real data.

Three parts, each on its own branch: two backend, then one frontend. No migration.

The rules of schema section 7, "Employee invitations and password reset", apply. Setting a password from the link is built already (Phase 0 Part 4).

## The five parts of Phase 3

| Part | What it covers | Scope |
| --- | --- | --- |
| 3a Staff accounts | This spec | 46, 57 |
| 3b Approvals | Goodwill refunds, room-type changes | 39, 40, 45 |
| 3c Disputes and debts | Stripe chargebacks, list of outstanding balances, write-off | 49, 52 |
| 3d Rooms | Room blocks, buildings, individual rooms, low availability alert | 42, part of 47, rest of 53 |
| 3e Prices and settings | Room types, prices, photos, tax rules, branch settings, audit trail pages | Rest of 47, 48, 44, 51 |

Order: approvals need two people, because nobody decides their own request, so accounts come first. 3b sets the new balance formula and 3c builds on it. Blocks, closed buildings and retired rooms in 3d share one inventory recount, which 3e reuses.

Not in Phase 3: voiding invoices (rest of 38) waits for Phase 5, because no invoice can be issued before then. The daily summary (43) waits for Phase 4, because it shows the same numbers as the dashboards.

### Agreed for the later parts

Terms the owner confirmed on 2026-12-31. Each part still gets its own session.

- **Goodwill refund** (3b): a gift. The guest never owes that money again, and it can only return money the hotel holds. Today the balance is the bill minus the money held, in the code and in the schema, so a goodwill refund would turn into a debt and could block check-out. 3b must change that formula.
- **Room-type change** (3b): moving a guest to a room of another type, up or down, always with an approved request. For a guest in house and for an Approved booking before check-in.
- **Mark as paid** (3c): opens the existing Record payment dialog. The debt settles itself when the money covers it. Only a write-off closes a debt without money.
- **Room block** (3d): one room is off sale from the first blocked night until the end date, and can be used again on the end date. Pending bookings count when overbooking is checked.
- **Closing a branch** (Phase 4, or another part of Phase 3 if it is built there), an acceptance criterion of that feature: moving a person and closing a branch must both lock the branch row, and the move must check that the branch is still open after it has the lock. A test runs both at the same moment (TC-055-04). Inviting a person needs the same lock and check.

## Language we agreed on

- **Suspend**: temporary. The person cannot sign in, and Reactivate undoes it.
- **Deactivate**: final. On a Pending account it also cancels the invitation.
- **Reactivate**: for Suspended accounts only. Role, branch and password stay as they were.
- **Within reach**: a Manager reaches the Receptionists and Supervisors of their own branch. A Super Admin reaches everyone.

## Decisions made

All by the owner on 2026-12-31, in the `/architect` session. Decision 6 and the clearer AC-4, 12, 14, 19 and 20 come from the check of this spec by a fresh session on the same day.

1. **Phase 3 has five parts**, as in the table above.
2. **The email of a deactivated account stays used up.** Reason: Suspend covers people who may return, a typing mistake can be corrected while the account is Pending, and it needs no migration. Cost: someone deactivated by mistake, or hired again later, needs another address.
3. **A change of role or branch ends all sessions of that person.** Reason: an open page would otherwise keep the old menu and the old branch's bookings on screen. Cost: what they were typing is lost.
4. **The Profile window of S04 waits for Phase 5**, with themes and languages. Reason: a manager can correct a name or phone, and "Forgot password" changes a password. Changing a password while signed in needs its own rules.
5. **An invitation can be resent once a minute for each account.** Reason: the schema names a resend cooldown without a value, and guest emails share the daily limit of the mail provider.
6. **For a Super Admin, the "Staff" page of a branch works like "Users", limited to that branch.** Reason: the list shows the branch's Managers, and the dialogs of a Manager's "Staff" page cannot edit them. One component and one set of rules serve both pages.

## Where every value comes from

| Value | Source | Status |
| --- | --- | --- |
| Name, email, role, phone, branch | Typed or chosen by the manager. A Manager's branch is always their own, set by the server | Decided |
| Status, last sign-in | `employees` | Decided |
| Branch name | `branches`, closed ones too | Decided |
| Life of the invitation | `app.auth.invitation-link-ttl`, 48 hours (S08) | Decided |
| Resend cooldown | New setting `app.auth.invitation-resend-cooldown`, 1 minute, counted from `created_at` of the newest `INVITE` token of the account | Decided |
| Field limits | Name 150 characters, email 254, phone in E.164 format (schema) | Decided |
| Email language | `preferred_locale`, `en` | Decided |
| Who did it | The signed-in employee | Decided |
| "Now" | Injected `Clock` | Decided |
| Reason for suspending | Optional text, kept in the audit entry | Assumed |
| Page size | 20 rows, 100 at most, as on the desk pages | Assumed |

## Acceptance criteria

### Part 1, list and invite (backend)

- AC-1: A Manager sees only accounts within reach. A Super Admin sees everyone, or one branch including its Managers. Receptionist and Supervisor get 403, signed out gets 401.
- AC-2: The list searches by name or email, filters by role, and has a stable order. Search text travels in the request body, never in a URL.
- AC-3: Any action on an account outside a Manager's reach gets 404, and nothing changes.
- AC-4: Nobody can act on their own account: 403 `OWN_ACCOUNT`. This is checked before AC-3, because a Manager's own account is outside their reach. If two Super Admins suspend each other at the same moment, only one succeeds, so one always stays active; the other gets 401, because their session has ended. This last case is built and tested in Part 2, with Suspend.
- AC-5: An invitation creates a `PENDING` account and queues one email with a 48-hour link. The person cannot sign in until they set a password.
- AC-6: A Manager can invite only Receptionists and Supervisors; another role gets 403. A Super Admin invites any role. A Super Admin account has no branch, and every other role needs an active one; otherwise 400.
- AC-7: An address that has an account in any status gets 409 `EMAIL_ALREADY_USED`, in upper or lower case. The answer does not say where or in which status. Two invitations at once give one account and one 409.
- AC-8: Resend works only while the account is Pending. The old link and its waiting email stop. Any other status gets 409 `ACCOUNT_CHANGED`.
- AC-9: A resend less than 1 minute after the newest invitation link of that account was made gets 429 `TOO_MANY_REQUESTS` with `Retry-After`. The live link and its email stay as they are. After exactly 1 minute it works. Of two resends at once, one succeeds and the other gets 429.

### Part 2, edit and status (backend)

- AC-10: Name and phone can change in every status except Deactivated. These changes end no session.
- AC-11: The email can change only while the account is Pending. The old link stops and a new one goes to the new address at once, without the cooldown of AC-9. In any other status the answer is 409 `ACCOUNT_CHANGED`, and an address already in use gets 409 `EMAIL_ALREADY_USED`.
- AC-12: A Manager changes roles only between Receptionist and Supervisor; another role gets 403. A Super Admin can change any role and branch, within the rules of AC-6. Role and branch can change in every status except Deactivated; any edit of a Deactivated account gets 409 `ACCOUNT_CHANGED`.
- AC-13: A change of role or branch ends every session of that person. The new access applies from the next request.
- AC-14: Edit sends the values the manager saw. If another person changed them since, the answer is 409 `ACCOUNT_CHANGED` and nothing is saved. A sign-in in between does not count as a change. An edit that changes nothing succeeds, ends no session and writes no audit entry.
- AC-15: Suspend works on Active accounts. It ends all sessions and any live reset link. Signing in with the right password then gets `ACCOUNT_NOT_ACTIVE`.
- AC-16: Reactivate works on Suspended accounts. The old password works again, but ended sessions and links stay ended. A sign-in lock that is still running also stays.
- AC-17: Deactivate works on every other status and is final. It ends sessions, links and waiting emails.
- AC-18: Suspend, Reactivate or Deactivate in a status it does not work on gets 409 `ACCOUNT_CHANGED`, and nothing changes.
- AC-19: A session refresh at the same moment as an action that ends sessions, or as a password reset, leaves no live session: none works after a role or branch change or a reset, and none comes back after Reactivate. Neither request gets a 500.

### Parts 1 and 2, audit

- AC-20: Every action that changes something writes one audit entry with the old and new role, branch or status. An edit writes one entry for all its changes: `EMPLOYEE_ROLE_CHANGED` if the role changed, otherwise `EMPLOYEE_UPDATED`. A change of name or phone names the field, not the value. Email addresses are masked; links and tokens never appear.

### Part 3, pages (frontend)

- AC-21: "Staff" and "Users" show real data without the "Sample data" label. "Users" has the role filter and the branch of each person. For a Super Admin, the "Staff" page of a branch has the same columns, filter, roles and dialogs, shows only that branch, and fills it in for an invitation.
- AC-22: Each row offers only the actions its status allows. A Super Admin's own row has them off, with the reason.
- AC-23: The dialog for a new role or branch says that the person will be signed out. The Deactivate dialog says that it is final, that the email is used up, and to suspend people who may return.
- AC-24: Every refusal has its own text and keeps what was typed. For the cooldown the page says when to try again. After a lost answer to an invitation it says to check the list first.

### All parts

- AC-25: `./mvnw verify`, `pnpm lint` and `pnpm build` pass. TC-046-01, 05, 06, 07 and TC-057-01 are written and pass, with new cases for the criteria above. The tracker, `test-cases.md` and `architecture.md` are updated.

## Assumptions

Listed in the plan the owner confirmed, not asked one by one.

- New invitations to different addresses have no cap.
- Nobody is emailed about a suspension, reactivation, deactivation or role change.
- Someone who changes branch keeps their old notices. Opening one gives "not found".
- A branch move is audited under the branch the person leaves.
- Suspending the only Manager of a branch is allowed. A Super Admin can act for the branch.

## Known limits

- If an invitation email fails for good, only Super Admins get the notice (Spec 06). The Manager just sees the account stay Pending.

## Open decisions

None. S02 item 46, S04, S08, S10 and S14 of the project documentation were brought in line with this spec (owner, 2026-12-31).

## How to build it

Merge the backend first.

1. **Part 1, list and invite.** `StaffAccountController` under `/api/v1/staff/employees` and `StaffAccountService` in `auth/`. Search as `POST /search`, as for reservations. Reuse the invitation link code of `PasswordService`. Map a clash on `employees_email_lower_key` to `EMAIL_ALREADY_USED`. Three new error codes: `OWN_ACCOUNT`, `EMAIL_ALREADY_USED`, `ACCOUNT_CHANGED`. Tests.
2. **Part 2, edit and status.** Each action locks the acting and the target account in id order, then checks the actor's status, role and branch again. If any of them changed, the actor's sessions have ended, so the answer is 401. Lock the target before reading the newest token, so the cooldown holds for two requests at once.
   - Compare the values the manager saw, not `version`: every sign-in raises `version`.
   - `SessionService.refresh` must lock the employee before the token. Today it locks only the token. Hibernate locks rows with `FOR NO KEY UPDATE`, which does not stop the insert of a new token for that employee. So an action can wait for the old token, end only the sessions it could already see, and leave the new one live. A password reset has the same gap today, and the same fix closes it.
   - Read in the code, not reproduced: write the failing test first. It must look for a session that is still live, not for a deadlock.
3. **Part 3, pages.** Connect `features/manager/sections/staff.tsx` for both pages (`ManagerSection` ignores its `admin` flag for "Staff" today; decision 6 needs it), add Reactivate and the phone field to Edit, and add mocked browser specs. The name limit there is 100 today; use 150.

A fresh session checked this spec against the code, the schema and S04 on 2026-12-31. Its findings are included above.
