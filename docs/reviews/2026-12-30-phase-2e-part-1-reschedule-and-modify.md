# Review, feature/booking-changes, 2026-12-30

**Reviewed by**: claude-sonnet-5-6 (author on another model)
**Scope**: 31 files, branch vs main (uncommitted and untracked)
**Verdict**: Approve with nits

## Summary
The change adds the preview, reschedule and modify endpoints of Spec 11 Part 1, and moves the early checkout repricing into the same code. Locking, inventory movement, the double amount check, the price rules and the branch checks match the spec. I found no blocker or major bug. The points below are small edge cases and test gaps. I did not run Maven.

## Minor

### 🟡 The room can be released without the staff having seen it, `src/main/java/com/esplenin/hotel_reservation/reservations/StayChangeService.java:194`
**Problem**: The commit compares only the four amounts. It does not compare whether the room is kept.
**Failing case**: The preview says the room is kept. Then another desk gives that room to a second booking for the new nights. The amounts stay the same, so the change saves, the room is released, the booking goes back to Pending and the guest gets the email.
**Why it matters**: AC-26 wants a warning before staff confirm a release. AC-10 names only the amounts, so the code follows the spec.
**Suggested fix**: Ask the owner. If the warning must be certain, send the released flag back with the amounts and refuse with AMOUNTS_CHANGED (or a new code) when it differs. Decide before Part 4 builds the dialog.

### 🟡 A lowered guest limit blocks a date change, `src/main/java/com/esplenin/hotel_reservation/reservations/StayChangeService.java:226`
**Problem**: The guest limit is checked also when the guest count does not change.
**Failing case**: A booking has 3 guests and the room type is later set to sleep 2. A late guest cannot be rescheduled. The answer is 400 TOO_MANY_GUESTS, and the reschedule request has no guest field to fix it.
**Why it matters**: There is no screen that edits room types yet, so this needs a direct data change today.
**Suggested fix**: Check the limit only when the guest count differs from the booked one.

### 🟡 Two paths have no test, `src/test/java/com/esplenin/hotel_reservation/StayChangeTests.java:472`
**Problem**: The amount test fails at the first check, before Stripe. No test changes the price between that check and the lock (the second half of AC-10). No test runs a date change that keeps its room at the same time as another desk assigns that room, which is what the room lock is for.
**Why it matters**: Both are money or room safety rules. Removing the second check or the room lock would probably leave the tests green.
**Suggested fix**: Let the Stripe cancel stub change the room type price before it answers, then expect AMOUNTS_CHANGED. Add one run of a modify and an assign at once on the same room, expecting no 500.

## Strengths
- One price method and one save method now serve early checkout and both new changes.
- Full added nights are refused before the guest's open payment is closed, and a test proves it.
- The repeatable read is set for one transaction only, with a test that the pooled connection is not changed.
- The two staff reads and the manage view now see one moment of the booking.

## Test coverage
AC-1 to AC-15 each have at least one test: rates and taxes, night movement, the last room race, the date change limit, room release, emails, refunds and balance, access for every role and another branch. The gaps are the two paths named above. A closed branch with added nights is also not tested.
