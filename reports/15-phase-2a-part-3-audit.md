# Audit Report — Phase 2a Part 3

Audited folder: `hotel-reservation/` (branch `feature/27-assign-room`, changes against `origin/main`)
Date: 2026-12-27
Files reviewed: 30 changed or new files, plus the code they call (manage booking, Stripe gateway and webhook, refund failure listener, outbox processor, inventory queries, security config, V1 constraints and triggers)
Status: fixed on the same day, with a test for guest cancel, staff cancel and No Show. The text below describes the code before the fix.

## Summary

| Severity | Count |
| --- | --- |
| Critical | 0 |
| High | 0 |
| Medium | 0 |
| Low | 1 |
| **Total** | 1 |

## Critical

None found

## High

None found

## Medium

None found

## Low

### L-1 — A waiting approval email can arrive after the booking was cancelled or marked a no-show

- **Category:** Functionality
- **Location:** `src/main/java/com/esplenin/hotel_reservation/reservations/ReservationService.java` lines 352-355 (the closing email is queued, the approval email is left waiting). The approval email is queued in `reservations/DeskActionService.java` lines 182-188 and retried by `notifications/EmailOutboxProcessor.java`.
- **Status:** Confirmed by reading the code, not run
- **Problem:** `close(...)` does not stop a `RESERVATION_APPROVED` email that is still `PENDING`. When the mail server refuses that email and the booking is then cancelled or marked a No Show, the closing email can go out first. The guest then reads "The hotel has confirmed your booking" after "Your booking is cancelled", up to a day later. Low, because it needs a failed send first and the manage page shows the right status.
- **How to fix it:**
  1. In `close(...)`, stop the waiting approval email before the closing email is queued. `EmailOutboxService.cancelWaitingFor` does this under a row lock and tells no staff.
  2. Do not do it in `release`: the stopped row keeps its `dedupe_key`, so assigning again would send nothing. Do not stop `BOOKING_CONFIRMED`: it carries the manage link.
  3. Make the stored reason neutral, because no newer code replaces this email.
  4. Test it for a cancellation and for a No Show.
- **Solution:**

  Before:
  ```java
  EmailTemplate template = closing.isNoShow() ? EmailTemplate.RESERVATION_NO_SHOW
          : EmailTemplate.BOOKING_CANCELLED;
  ```
  After:
  ```java
  // One that waits for a retry must not say "confirmed" after this.
  emails.cancelWaitingFor(EmailTemplate.RESERVATION_APPROVED, ENTITY_TYPE, id);
  EmailTemplate template = closing.isNoShow() ? EmailTemplate.RESERVATION_NO_SHOW
          : EmailTemplate.BOOKING_CANCELLED;
  ```

## Top Priorities

1. L-1 — a guest can be told that a cancelled booking is confirmed
