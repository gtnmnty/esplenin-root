# Review, feature/staff-accounts-invite, 2026-12-31

**Reviewed by**: Claude Sonnet 5.6 (author on Claude Opus)
**Scope**: 28 files (18 changed, 10 new), uncommitted; Spec 12 Part 1 (AC-1 to AC-9, AC-20 for list, invite and resend)
**Verdict**: Approve with nits

## Summary

The change adds the staff list, invitation and resend, and moves `violates` and `masked` into shared places. Reach, the own-account rule, the recheck of the actor under the row lock, the cooldown and the replaced link and email all hold in the code. I found no blocker, major or minor defect. The review is by reading the code; Maven, tests and Docker were not run.

## Nits

- ⚪ `src/main/java/com/esplenin/hotel_reservation/reservations/CheckoutIntentService.java:245`, `Constraints.violates` also matches the database message, where the removed `isConstraint` matched only the constraint name. `logServerErrorDetail: false` keeps row values out of the message, so I traced no case that behaves differently.

## Checked, no finding

- Locks: invite and resend lock in one order (`StaffAccountService.lock`). Nothing else locks two employee rows. FK inserts (audit, notifications) do not conflict with the `FOR NO KEY UPDATE` row lock.
- Email job: `cancelWaiting` waits for a claim, and a failed send does not revive a stopped row. A successful send of an old link can still mark it `SENT`, but the link is revoked.
- Refusals: an account out of reach answers 404 before its status or cooldown is read. `EMAIL_ALREADY_USED` names no branch or status.
- Logs and audit: the request and row records hide their values in `toString`, server error detail is off, the audit address is masked, and no token or link is audited.
- `DeskActionService` keeps its old behaviour: `violates` and `masked` moved unchanged.

## Strengths

- The actor is checked again under the lock, with a test for suspended, deactivated, role change and branch move.
- The concurrency tests hold the row lock and wait for real waiters instead of relying on timing.
- Taking the typed name out of the invitation email closes a text injection route to an unchecked address.

## Test coverage

The four new test classes cover the criteria of Part 1, including concurrent invite and resend, resend against the email job and against set-password, limits and log output. I saw no untested branch of weight. I read `StaffAccountTests` in full and only parts or test names of the three edge classes.
