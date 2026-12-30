# Review, feature/booking-guest-email, 2026-12-30

**Reviewed by**: Claude Sonnet 5.6 (author: another model)
**Scope**: 15 files, one commit (47746e9), feature/booking-extend to feature/booking-guest-email
**Verdict**: Approve with nits

## Summary

This adds `POST /staff/reservations/{id}/guest-email`. A Supervisor or higher can move a staff booking to the right address. Old links stop, waiting emails stop, the new address gets a link and the old one gets a short notice. AC-20 to AC-24 are met. No security hole or data leak was found in the normal flow. The findings below are small. The review is by reading the code; no tests were run.

## The fixes that were checked

1. The approval email key has a hash of the address: right, with one gap (first Minor below).
2. No EMAIL_FAILED notice for the notice to the old address: right and complete. `ReservationProblemListener.emailFailed` is the only listener of that event.
3. Correcting back stops the waiting notice: right and complete. Both addresses are stored in lower case, so the compare works. A notice that is being sent at that moment is not brought back by a failed send.
4. `canCorrectEmail` is false when no new link can be sent: right. It uses the same `canResendLink` that the POST checks. No test covers it (second Minor below).

## Minor

### 🟡 Correcting back can leave the guest without the approval email, `src/main/java/com/esplenin/hotel_reservation/reservations/DeskActionService.java:791`

**Problem**: A stopped email keeps its dedupe key. Staff assign a room, so the approval for address A waits. A Supervisor corrects to B (the approval is stopped), then back to A. The room is released and assigned again. The key is the same as the first one, `isQueued` is true, and nothing is sent.
**Why it matters**: A never got the approval email and never will. The comment "Once for each address" reads as if each address gets one.
**Suggested fix**: When the correction stops a waiting approval, also clear the dedupe key of that row, so it can be queued again. Add the A, B, A case to `ac22_theApprovalWaitingForTheOldAddressStopsAndTheNextOneGoesToTheNewAddress`.

### 🟡 No test for an open booking that can get no new link, `src/main/java/com/esplenin/hotel_reservation/reservations/StaffReservationService.java:145`

**Problem**: `CorrectEmailTests` checks `canCorrectEmail` false only for online, cancelled and checked out bookings. No test moves the clock past the check out date plus the grace days on an open staff booking.
**Why it matters**: This was one of the fixes. It can break and no test will fail.
**Suggested fix**: One test. Move the clock past the link window, expect `canCorrectEmail` false, `409 CONFIRMATION_NOT_AVAILABLE` on the POST, and no change to the data (the links must still work after the rollback).

## Nits

- ⚪ `src/main/java/com/esplenin/hotel_reservation/reservations/ManageBookingService.java:81`, a guest cancel that read the old link just before the correction committed still cancels after it, because `cancelByGuest` does not check the token again under the lock. The window is very small. No change needed unless the owner wants it closed.

## Strengths

- The change is under the reservation lock, in one transaction, so a refusal from `resendLink` rolls back the revoked links and stopped emails.
- `EnumSet.complementOf` means a new email template is stopped by default.
- The tests send the real emails and check that the old one has no link and no new address, and that the new link opens the booking.
- The request record hides the address and reason in `toString`, and a test checks the logs.

## Test coverage

Roles and branches, validation, the source and status rules, the open balance refusal, links, emails, audit and history are covered. Not covered: the expired link window, and the A, B, A approval case.

## After the review

- First Minor: fixed. An email that is stopped before it was sent gives up its key, so the same email can be queued again. The A, B, A case is in the test.
- Second Minor: fixed. `ac21_aBookingWhoseLinksHaveExpiredIsNotOfferedAndNothingChanges` covers it.
- Nit: fixed. With an open online payment the window is as long as the answer of Stripe, and a tester reproduced it. The guest's link or session is now checked again under the lock. `ac22_aGuestsCancellationThatACorrectionOvertakesIsRefused` covers it.
