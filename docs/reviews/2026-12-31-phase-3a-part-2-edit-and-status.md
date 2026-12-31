# Review, feature/staff-accounts-edit, 2026-12-31

**Reviewed by**: sonnet (author on opus)
**Scope**: 24 files (14 modified, 10 new), uncommitted on top of feature/staff-accounts-invite
**Verdict**: Approve with nits

## Summary
Part 2 of spec 12 adds edit, suspend, reactivate and deactivate, and makes refresh and sign-out lock the employee row before the refresh token. I traced the lock order of employee, refresh token, verification token and outbox rows, and the authorization, reach and "seen values" checks, and found no blocker, major or minor defect. Refresh reuse detection, sign-in lock counting and the sign-in error answers are not weaker, and the invite validation rules are unchanged after the move into `StaffName` and `StaffEmail`. Tests were read, not run.

## Nits
- ⚪ `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/auth/StaffAccountService.java:116`, `next` holds the new values in a type named `SeenAccount`; a neutral name such as `AccountValues` would fit both uses.
- ⚪ `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/auth/RefreshTokenRepository.java:19`, the comment says the token lock orders two refreshes, but the employee lock in `SessionService.lockToken` now does that first.

## Strengths
- Every path that ends sessions or links takes the employee row lock first, and two-account actions lock in one order. The acting account is checked again under that lock, which covers two Super Admins acting on each other.
- Sign-in compares the password hash again under the lock. This works because `open-in-view` is false, so the locked row is a fresh load.
- The email clash is checked before the update, with the unique index as the backstop, so swapped addresses do not deadlock.
- Edits are refused before anything changes, out-of-reach accounts answer 404 before any status is revealed, and request records hide personal data in `toString`.
- The concurrency tests hold real row locks and assert on live sessions, not only on status codes.

## Test coverage
Good. The new test classes cover AC-4 (last case) and AC-10 to AC-20, including both orders of the races between refresh, sign-out, sign-in, reset, resend, invitation acceptance and each action. No untested new branch worth raising. The suite was not run during this review.
