# Review: Spec 13 Part 1, requests and goodwill refunds (backend), 2027-01-01

Reviewed by Opus, written by Sonnet (different models, both Claude). 49 files, `origin/main...7161917`.
Verdict: CHANGES

No wrong result was found in the code. One Major: a money rule that no test covers. The app and the test suite were not run, as the brief asked. All paths are in `hotel-reservation/`; `.../` is `src/main/java/com/esplenin/hotel_reservation/`.

## Major · Stay changes use the kept amount, but no test has a gift there · .../reservations/StayChangeService.java:133 and :267

What happens: reschedule, modify and extend now compare the money held with the bill less goodwill, in the preview (267) and in the save (133). Put the plain bill back in both lines and no test has a booking that would notice. For a guest with a gift of 50, the preview of an extension would then show 50 too much to pay, and a cheaper stay would return 50 too little until check-out. The build note names stay changes as one of the places for the rule. The same gap exists for a bill that falls below the gift (`.../reservations/ManageBookingService.java:211`, `.../reservations/CheckOutService.java:242`): AC-16 says "never more than the bill", and no test reaches that limit.
PROOF: `git show 7161917:<file> | grep -ci goodwill` → `StayChangeTests 0`, `ExtendStayTests 0`. The only classes on `ApprovalTestBase` are `GoodwillMoneyTests` and `GoodwillRequestTests`, and `git grep -i "extend\|reschedul\|modify\|/change"` finds no stay change in them. Their one gift as large as the bill is followed by a charge, never by a smaller bill. The mutation itself was not run.
Fix: add three tests: a gift, then an extension (preview balance and what stays waiting); a gift, then a shorter stay (refund); a gift, then an early checkout to a bill below the gift (`goodwillMinor` equals the bill on `/manage` and in the email). The verifier may be adding these now.
Cause tag: untested-rule

## Judged, no finding

- **The unpaid limit** (`.../reservations/CheckoutIntentService.java:556`). The narrower rule is right, and the build note is wrong. `StripeWebhookTests.ac24_aReservationWhoseMoneyWasRefundedOrIsDisputedCountsAsUnpaidAgain` needs a booking that was paid and refunded to count. "Nothing paid" alone would break it. A gift together with another refund is safe too: on an open booking the app returns only what is above the kept amount, so nothing is left only when the gifts cover the whole bill. One effect to know: when such a booking later grows (a longer stay), its label is `UNPAID` but it still does not count towards the limit. That follows AC-17 as written.
- **Changed tests.** Each change is asked for. `BillViewsTests`, `DeskPaymentTests` and `StripeWebhookTests`: everything went back and money is owed, so `UNPAID` (AC-17). `RepeatRefundTests`: the goodwill refusal is gone because the spec replaces that part of Spec 08 AC-4, and AC-10 has its own tests. `CheckOutTests`, `ManageBookingTests` and `StaffReservationTests`: new fields only. `REFUNDED` is still tested for closed bookings.
- **The plain bill.** Every use of `billMinor` and `getTotalMinor` was read. What is left only shows the bill or works out a price difference. The history list shows the bill without the gift, and the spec does not ask for more.
- **Locks.** Asking, deciding, withdrawing, check-out, charge, void, correction, cancel, the No Show job and a late card payment all take the reservation row first, and read the request and the payments after it. Refund rows then lock their payment, as a void after check-out already does. No Stripe call is made while approving.
- **`V7`.** It takes a short full lock on `notifications` and checks all rows, exactly as `V6` did. Fine for this table. An older version of the app cannot read an `APPROVAL_DECIDED` notice, so a rollback after the first decision breaks the notice list of that person.

## Unplanned

Nothing that matters.

## Can be deleted

- `.../reservations/dto/RoomChange.java:4` and `.../reservations/dto/TargetRoom.java:6` are always null until Part 2. They only fix the shape of the answer that the spec shows. Keep them if Part 2 follows at once.

## Minor

- `.../reservations/ApprovalService.java:298`: `Map.of` refuses null, and a room-type change has no amount. Rejecting one would answer 500. No route can create one yet, so Part 2 has to change this line.
- `.../reservations/StaffReservationService.java:112`: `bill` now holds the bill less goodwill, while `bill` at line 138 is the real bill. Name it `payable`, as line 140 does.
- `.../reservations/CheckOutService.java:223`: works the kept amount out again, where `reservationService.keptMinor(reservation)` gives the same. The build plan asks for one place.
- `.../reservations/ApprovalService.java:82`: locks the booking before the branch check. `onRequest` (line 229) and `DeskActionService` check first. Harmless today, but a person of another branch can hold up a booking for a moment.
- `.../reservations/ApprovalService.java:305`: a requester who moved to another branch gets the decision notice of the old branch, and its link leads to 404. AC-14 asks for the notice, and it holds no guest data. Decide in Part 3 what the page shows.
- `src/test/java/com/esplenin/hotel_reservation/GoodwillMoneyTests.java:279`: full class names inside the code instead of imports.
- Docs: Spec 08 AC-4 still refuses a goodwill refund, Spec 03 (line 101) still gives `REFUNDED` for every booking with nothing left, and the Spec 13 build note still describes the other unpaid rule.

## Security

- S1 `.../reservations/ApprovalService.java:59`, `:131`, `:150`, `:174`, `:204`, `:233` holds: role on the service, branch from the session, 404 for another branch, also for a requester who moved.
- S2 not touched.
- S3 `.../reservations/dto/GoodwillRequest.java:10` holds: above 0, 1 to 255 characters, storable text; the amount is subtracted from the limit, so it cannot overflow.
- S4 holds by the existing CSRF check; each new route is tested without the token.
- S5 `.../reservations/ApprovalService.java:184` holds: the maximum is checked again under the lock, and the database refuses refunds above the payment.
- S6 `.../reservations/ApprovalService.java:235` holds (read in the code; approve against approve, reject and withdraw have tests, approve against check-out, charge and cancel do not).
- S7 not touched.
- S8 holds: refunds are only saved; the existing job sends them.
- S9 `.../reservations/ApprovalService.java:310` holds: the email and `/manage` get amounts only, never the reason or the remarks. Notices hold no guest data.
- S10 `.../reservations/ApprovalController.java:41` holds: 100 rows at most, one open request of a kind, a fixed number of queries.
- S11 `.../reservations/ReservationService.java:582` holds: one audit entry for each step.
- S12, S13 not touched.

SAFE BECAUSE: every comparison of money held with the bill goes through the bill less approved goodwill, under the reservation lock (read in the code). A model of these rules, 60,000 random bookings with payments, gifts, charges, voids, corrections, failed refunds and check-outs, found no gift that became a debt, no refund above its payment, no debt beside a waiting desk refund, and no money stuck after check-out. The same model with the plain bill at check-out failed at once. It is a copy of the rules in Python, not a run of the app. It leaves out disputes, parallel requests and payments that arrive late.
