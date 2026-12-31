# Audit Report — Staff accounts, Part 2 (Phase 3a)

Audited folder: `hotel-reservation/` (`feature/staff-accounts-edit`, uncommitted changes on top of `feature/staff-accounts-invite`)
Date: 2026-12-31
Files reviewed: 15 production files (10 changed and 5 new), and the changed and new test files. Also the sign-in, password, outbox and branch code they rely on.

The same session that wrote this code audited it, by reading, before the testers and the review by another model. Backend files are under `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/`.

## Summary

| Severity | Count |
| --- | --- |
| Critical | 0 |
| High | 0 |
| Medium | 1 |
| Low | 4 |
| **Total** | 5 |

## Critical

None found

## High

None found

## Medium

### M-1 — Signing in again after the access token expired leaves the old session alive

- **Category:** Security
- **Location:** `auth/AuthCookies.java`, `REFRESH_PATH`; `auth/AuthController.java`, `signIn`
- **Status:** Confirmed, found after the audit. Older than Part 2. **Fixed** the same day.
- **Problem:** Sign-in ends the session the browser already had. The refresh cookie was limited to `/api/v1/auth/session`, so the browser never sent it to `/api/v1/auth/sign-in`, and the access cookie is gone after 15 minutes. After that, nothing named the old session, and its refresh token kept working for up to 7 days. The existing test sent both cookies by hand, which hid it.
- **How it was fixed:** The path is `/api/v1/auth`, and `signIn` finds the old session through the refresh cookie only. `AuthFlowTests` now has a cookie jar that follows Path and Max-Age. Signing out with an expired access token already worked, because that endpoint is below the old path; it has a test now.

## Low

### L-1 — One method finds the changes, audits them and saves them

- **Category:** Readability
- **Location:** `auth/StaffAccountService.java`, `save` (removed since)
- **Status:** Confirmed. **Fixed** the same day.
- **Problem:** The method used the emptiness of the audit values to decide whether anything had changed. A field added later without an audit line would silently not be saved.
- **How it was fixed:** `edit` compares the old and the new values as one `SeenAccount` record. The audit values are built in a method of their own, `auditEdit`.

### L-2 — A person can be moved into a branch that closes at that moment

- **Category:** Functionality
- **Location:** `auth/StaffAccountService.java`, `requireOpen`
- **Status:** Confirmed. **Deferred** to Phase 4, together with L-1 of report 21.
- **Problem:** The branch is checked without a lock. Nothing in the app can close a branch yet, so it cannot happen today.
- **How to fix it:** Lock the branch row there and where the branch is closed. The tracker has the note.

### L-3 — Two edits that swap addresses deadlock

- **Category:** Functionality
- **Location:** `auth/StaffAccountService.java`, `edit`
- **Status:** Confirmed by a tester with a failing test, after this audit missed it. **Fixed** the same day.
- **Problem:** Two people set the addresses of two Pending accounts to each other's at the same moment. Each update waited for the other one in the unique index. PostgreSQL stopped one, which got a 500 in place of 409 `EMAIL_ALREADY_USED`. Nothing was saved.
- **How it was fixed:** `edit` looks for the address before the update, so neither waits. The unique index still decides between two new claims of a free address.

### L-4 — Half an emoji is saved as "?"

- **Category:** Functionality
- **Location:** `validation/StaffName.java`, and the text fields below
- **Status:** Confirmed. **Fixed**: staff names first, then every other text field the same day (owner said yes). `validation/StorableText` is the one rule, and `StorableTextTests` checks every text field of every request, also of one added later.
- **Problem:** JSON can carry an unpaired surrogate (`"\ud83d"`). PostgreSQL gets "?" in its place, with no error. A name of the same kind is now refused with 400.
- **Same problem elsewhere:** checked on 2026-12-31 by running every text field of every request through its validation, and some through the API. This is how it was before the fix.
  - Guest email, the one that matters: `CreateCheckoutIntentRequest`, `StaffBookingRequest`, `GuestEmailRequest`. A public checkout with half an emoji in the address was accepted, stored as `hana?@example.test`, and the code was queued for that address.
  - Guest name: `CreateCheckoutIntentRequest`, `StaffBookingRequest`. Stored with "?".
  - Reasons, notes, payment and refund references and the charge description, in the requests of `reservations/`, `payments/`, `billing/`, and `SuspendEmployeeRequest`. Stored with "?", also in the audit log.
  - Only looked up, never stored: the sign-in, forgot-password and history-link emails, `GuestEmailRequest.currentEmail`, the token of a link, and both search texts. They match as if "?" had been typed.
  - Password: half an emoji counts as "?", so the two passwords are the same one. Whoever sets it can still sign in. Left as it is: a password is only hashed.
  - Not affected: the staff email, phone, country code and the email code, which already refuse it. There are no usernames.

## Older problems fixed with this part

These were in the code before this change. A test was seen to fail first for the first three; the testers reproduced the fourth and fifth.

- A session refresh at the same moment as a password reset left the new session alive.
- A sign-out at the same moment as a password reset could deadlock, and one of the two answered 500. Spec 12 names only the refresh.
- A sign-in with the old password, checked just before a password reset finished, opened a session after it.
- A sign-out without the refresh cookie could miss the token that a refresh was adding at that moment.
- A sign-in during a role change answered with the old role, so the page would show the old menu.

`SessionService` now locks the employee before the token everywhere, and `SignInService` compares the password hash again under the lock.

## Top Priorities

1. L-2 — when closing a branch is built (Phase 4).
