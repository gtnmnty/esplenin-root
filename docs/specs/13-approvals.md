# 13 · Approvals (Phase 3b)

**Status**: Implemented
**Date**: 2027-01-01
**Scope**: S02 items 39, 40, 45, and the refund and change emails of 11
**Approved by**: Monty (project owner), 2027-01-01

This is the second of five Phase 3 parts (see Spec 12).

## Summary

Staff ask for two things that need a second person: a goodwill refund, or a move to another room type. A Supervisor or higher approves or rejects, and approving carries it out at once. The Approvals pages of the Supervisor, Manager and Super Admin get real data. Four parts, each on its own branch: two backend, then two frontend.

## Language

- **Goodwill refund**: a gift. The guest never owes that money again, and it is never more than the money the hotel holds (Spec 12). It first lowers what the guest still owes, and the rest goes back.
- **Room-type change**: moving a guest to a room of another type, up or down, always with an approved request. For a guest in house and for an Approved booking before check-in (Spec 12).
- **Request**: any staff member of the branch asks, with a reason. The booking does not change, and the room asked for is not held.
- **Decide**: another person, Supervisor or higher, approves or rejects. Approving carries it out at once.
- **Withdraw**: the person who asked takes their own open request back. Nobody else can.
- **Kept amount**: the bill (room total plus charges with their tax) minus approved goodwill, never below 0. For a Cancelled or No Show booking it is 0.

## Requirements

**Part 1, requests and goodwill refunds (backend)**

- AC-1: Any staff role of the branch can ask for a goodwill refund on a booking that is not Cancelled or No Show, also after check-out. The amount is above 0, and the reason has 1 to 255 characters. Another branch gets 404, signed out 401.
  Proof: integration test: every role asks, also after check-out; amount 0, an empty and a 256 character reason, a closed booking, another branch and signed out are refused.
- AC-2: An amount above the money held or the kept amount gets `GOODWILL_TOO_LARGE`, when asking and again when approving.
  Proof: integration test: one minor unit above the maximum is refused when asking, and when approving after the money held went down.
- AC-3: A second open request of the same kind on a booking gets `REQUEST_ALREADY_OPEN`. Of two at the same moment, one is saved.
  Proof: integration test: two requests at the same moment leave one row.
- AC-4: A Supervisor approves while goodwill already approved plus this amount is at or below the limit. One minor unit above it, they can neither approve nor reject (`NEEDS_MANAGER`). A Manager or Super Admin decides any amount. With a limit of 0, a Supervisor decides none.
  Proof: integration test: exactly at the limit, one minor unit above it, a split into two requests, and a limit of 0.
- AC-5: The requester gets `OWN_REQUEST` on approve and reject, whatever their role.
  Proof: integration test for each role that can decide.
- AC-6: A Receptionist gets 403 on the list, details, approve and reject. A Supervisor or Manager sees only their own branch; the id of another branch's request gets 404 on every route.
  Proof: integration test for each role and for the other branch on every route. Every new route that changes something, sent without the CSRF token, gets 403.
- AC-7: Approving creates refund rows for what goes back, in the same transaction, newest payment first, with the request and the approver. Card refunds go to Stripe; the rest waits at the desk with its notice. When the whole gift lowers the debt, there is no refund row.
  Proof: integration test: refund rows, order of payments, card and desk, and a gift that only lowers the debt.
- AC-8: A gift of 50 on a bill of 300 lowers the debt first. Paid 300: 50 goes back, owes 0. Paid 280: 30 goes back, owes 0. Paid 90: nothing goes back, owes 160. A debt after check-out ends when nothing is owed any more.
  Proof: integration test with the three amounts of this criterion, and a debt that ends.
- AC-9: Later changes respect the gift.
  - Paid 300, gift 50, then an early checkout to a bill of 200: 100 goes back. A cancellation instead returns the remaining 250.
  - A charge of 30 while the 50 waits at the desk leaves 20 waiting and nothing owed.
  - Paid 330 with a charge of 30, gift 50, checked out, charge voided: 30 goes back.
  - Paid 200 of 300, checked out, gift 50, then a card payment of 100 that was already open arrives: 50 goes back and the debt ends.
  - Paid 300 in cash, gift 50 waits at the desk, then the payment is corrected: the waiting refund is canceled and the guest owes 250.
  Proof: integration test for each of the five examples.
- AC-10: A failed goodwill card refund can be recorded or sent again under the existing rules, with the request and approver on the new row. A check-out or another change may send the same money first as its own automatic refund, as for every failed refund; then nothing is left to record. The guest never gets it twice.
  Proof: integration test: a failed goodwill refund is recorded, sent again, and sent by a check-out; the sum that goes back never grows.
- AC-11: Rejecting needs remarks of 1 to 255 characters. Remarks are optional when approving.
  Proof: integration test: remarks missing, empty, 255 and 256 characters.
- AC-12: Only the requester can withdraw, and only an open request; anyone else in the branch gets 403. Another branch gets 404, also a requester who has moved there. Cancelling a booking or marking it No Show, also by the job, closes its open requests as `CANCELED`. Check-out closes an open room-type change; a goodwill request stays open.
  Proof: integration test: withdraw by the requester, a colleague and a moved requester; cancel, No Show by hand and by the job, and check-out.
- AC-13: Of two decisions, or a decision and a withdrawal, at the same moment, one succeeds and the other gets `REQUEST_CHANGED`. The money goes back once.
  Proof: integration test with parallel requests: approve twice, approve with reject, approve with withdraw.
- AC-14: A new request notifies the active Supervisors and Managers of the branch, except the requester. For one that needs a Manager, only Managers. If nobody in the branch may decide it, every Super Admin is notified. A decision notifies the requester only.
  Proof: integration test: who gets a notice, with and without someone in the branch who may decide.
- AC-15: Asking, approving, rejecting and closing each write one audit entry (`APPROVAL_REQUESTED`, `APPROVAL_APPROVED`, `APPROVAL_REJECTED`, `APPROVAL_CANCELED`) with type, amount or room, and reason or remarks. No guest data.
  Proof: integration test: one entry for each action, with these fields and no guest data.
- AC-16: The guest gets one email for an approved goodwill refund: the amount, how much of it lowers what they owe, how much goes back and whether that is to the card or by the hotel, and what is left to pay. It never contains the reason or remarks. `/manage` and the bill email show goodwill as its own line, never more than the bill, so the sums add up.
  Proof: integration test: the email text, `/manage` and the bill email, with sums that add up.
- AC-17: The payment label compares what was paid with the kept amount. Paid 300, gift 50 still at the desk, charge 50 added: `PAID`. A booking that owes money after everything paid went back shows `UNPAID`, not `REFUNDED`. A booking whose money all went back as goodwill does not count towards the guest's limit of unpaid bookings.
  Proof: integration test: the label in both examples, and a third unpaid booking after a full goodwill refund.
- AC-18: The number of queries for a list page does not grow with the number of rows.
  Proof: integration test that counts the queries for 1 row and for 20 rows.

**Part 2, room-type change (backend)**

- AC-19: It can be asked for and approved for an Approved booking until its check-in date ends, and for a guest in house before the check-out date. Any other booking is refused.
  Proof: integration test: each status, the last day and the day after.
- AC-20: Rooms offered belong to another active type of the branch that sleeps the guests, are usable, and are free for the stay. In house they are also ready and empty. The types must have a room left on every night that changes.
  Proof: integration test: a room of the same type, an inactive type, a type too small, a taken room, a room not ready, and one full night.
- AC-21: The preview writes nothing. Approving sends the amounts seen; other amounts get `AMOUNTS_CHANGED`, checked before Stripe is called and again under the lock.
  Proof: integration test: the database is unchanged after a preview; other amounts are refused, before Stripe and under the lock.
- AC-22: Four nights at 100, one slept, new type at 150: the room total is 550 before taxes. Before check-in it is 600. Booked taxes apply to the new prices: a percentage tax follows them, and a fixed tax per night stays the same. `required_payment_minor` does not change.
  Proof: integration test with these numbers, one percentage tax and one fixed tax per night.
- AC-23: Approving does all of this in one transaction: releases the changed nights of the old type, claims them for the new one, sets type and room, reprices, and settles the money (`BOOKING_MODIFIED`). In house, the old room goes into cleaning.
  Proof: integration test: nights of both types, room, price, refund and cleaning after approving.
- AC-24: If a night is full or the room was taken, nothing changes and the request stays open. For the last room of a type, one of two approvals wins. Two guests swapping types at the same moment never cause a 500.
  Proof: integration test with parallel approvals for the last room, and a swap of two types.
- AC-25: An open online payment is closed at Stripe first, as for other changes. A dearer room raises the balance, and existing check-out rules apply. It does not count as a date change.
  Proof: integration test: the open payment is canceled at Stripe before the change; the date change count stays.
- AC-26: The guest gets a `BOOKING_CHANGED` email with the old and new room type and total. The change also writes `RESERVATION_MODIFIED`.
  Proof: integration test: the email and the audit entry.
- AC-27: A transfer within the same type still needs no approval. A Supervisor cannot change the type without a request.
  Proof: integration test: a transfer within the type passes, a transfer to another type is refused for a Supervisor.

**Part 3, Approvals page and goodwill (frontend)**

- AC-28: The Supervisor, Manager and Super Admin pages show one Approvals section with real data, both tabs, and no "Sample data" label. A Manager sees it once in the menu.
  Proof: mocked browser spec for each of the three roles.
- AC-29: A row names the room and its type, or the amount. The page can also show decided requests. A request with a `problem` opens, says why, and can still be rejected. "Needs Branch Manager" and "Your request" are shown, and buttons that cannot work are off with the reason.
  Proof: mocked browser spec: open and decided rows, a `problem`, and the buttons that are off.
- AC-30: "Goodwill refund" on a booking shows the maximum, and is off with a reason when nothing can be given. The booking shows its requests, decisions, remarks and "Withdraw". For someone who may decide, an open request links to itself in Approvals; for a Super Admin with that branch selected.
  Proof: mocked browser spec: the maximum, the reason when it is off, withdraw, and the link.
- AC-31: `/manage`, the check-out dialog and the bill show the goodwill line. The approve dialog says how much lowers the debt and how much goes back. The dialog that corrects a payment says that goodwill stays. Both notices, `APPROVAL_REQUESTED` and `APPROVAL_DECIDED`, open the booking.
  Proof: mocked browser spec for each of these screens and both notices.
- AC-32: Every error has its own text and keeps what was typed. After a lost answer, the page reloads the request before offering the button again.
  Proof: mocked browser spec for each error code, and for a lost answer.

**Part 4, room-type change (frontend)**

- AC-33: "Change room type" shows the types and rooms, then the new total, the difference, and the refund or balance, before sending. It says that the room is not held.
  Proof: mocked browser spec: types, rooms, amounts and the note about the room.
- AC-34: The approve dialog shows the live price and says that the guest moves at once. After `AMOUNTS_CHANGED` it shows the new amounts and asks again.
  Proof: mocked browser spec: approve, `AMOUNTS_CHANGED`, approve again.
- AC-35: All parts: `./mvnw verify`, `pnpm lint` and `pnpm build` pass. TC-039-01 to 03, TC-040-01 and 02, and TC-045-01 pass, with new cases for the rest.
  Proof: these three commands, and the named cases in `context/test-cases.md`.
- AC-36 (added 2027-01-01 on the owner's word, after Part 4): While a booking is open, `/manage` tells the guest how much of a failed card refund is still owed, and to contact the hotel. It is never more than the money held above the bill less goodwill. The line goes once the refund is sent again or recorded. A refund that Stripe refused because the money was returned before is not told. This counts for every failed card refund, not only goodwill. After check-out and on a closed booking the page already did so.
  Proof: integration tests for a failed, repeated, recorded and partly used refund and for a voided charge; mocked browser spec for the line.

## Decision

By the owner on 2027-01-01, in the `/architect` session. Two independent critics read the plan before it was saved.

1. **New balance formula.** Balance = kept amount minus money held, never below 0. Goodwill is the sum of the approved requests of the booking, not of its refund rows. A gift therefore never becomes a debt, also when its refund later fails or is netted against a new charge. Approving lowers what the guest owes first; only the rest goes back. Reason: a guest should not get money back and then have to pay it again.
2. **In house, the new price counts from tonight on.** Nights already slept keep their price and stay sold from the old type. Before check-in, all nights change.
3. **The Supervisor limit counts the whole booking**: goodwill already approved plus this request. Reason: a large refund could otherwise be split into small ones.
4. **A failed goodwill card refund keeps its approval.** It follows the rules of every other failed card refund.
5. **The requester gets an `APPROVAL_DECIDED` notice.** Migration `V7` adds the type.
6. **One Approvals page for all three roles**, with both kinds of request. This departs from S04 page 15, where a Manager sees only refunds above the limit. Reason: a lone Supervisor's own request would otherwise reach nobody.

**New packages**: none

## Feature design

### Where every value comes from

| Value | Source | Status |
| --- | --- | --- |
| Goodwill amount, reason, remarks, target room | Typed or chosen by staff, checked by the server | Decided |
| Largest possible goodwill | The smaller of money held and kept amount | Decided |
| Supervisor limit | `system_settings.supervisor_refund_limit_minor` of the branch | Decided |
| "Needs Branch Manager" | Computed when the request is made, stored in `needs_manager` | Decided |
| New nightly price | `room_types.price_minor` of the new type at approval | Decided |
| Taxes | The booked tax lines, applied again (Spec 11 decision 1) | Decided |
| Rooms offered | Active types that sleep the guests, and their free rooms | Decided |
| What goes back | The smaller of the gift and the money held above the new kept amount; newest payment first, sparing open failed refunds (`refundSparingFailed`) | Decided |
| Tonight | Injected `Clock`, branch timezone | Decided |
| Page size | 20 rows, 100 at most | Assumed |

### API surface

All under `/api/v1/staff`, money in minor units. The two requests on a booking answer with the booking, as today. Approve, reject and withdraw answer 204, and the page loads its data again.

| Route | Request | Who |
| --- | --- | --- |
| `POST /reservations/{id}/goodwill-refund` | `{"amountMinor": 5000, "reason": "Noise at night"}` | Receptionist and higher |
| `GET /reservations/{id}/room-type-change/rooms` | none | Receptionist and higher |
| `GET /reservations/{id}/room-type-change?roomId=...` | none | Receptionist and higher |
| `POST /reservations/{id}/room-type-change` | `{"roomId": "...", "reason": "Wants a balcony"}` | Receptionist and higher |
| `GET /approvals?type=GOODWILL_REFUND&status=PENDING&page=0&size=20` | `branchId` for a Super Admin | Supervisor and higher |
| `GET /approvals/{id}` | none | Supervisor and higher |
| `POST /approvals/{id}/approve` | `{"remarks": null, "amounts": {...}}`; `amounts` only for a room-type change | Supervisor and higher |
| `POST /approvals/{id}/reject` | `{"remarks": "Already given a discount"}` | Supervisor and higher |
| `POST /approvals/{id}/withdraw` | none | The requester |

The list holds one status at a time, `PENDING` when none is given. Open requests come oldest first, decided and closed ones newest first, then by id. One row:

```json
{"id": "...", "type": "GOODWILL_REFUND", "status": "PENDING", "reservationId": "...",
 "reservationNumber": "MNL-7K2P", "amountMinor": 5000, "currency": "PHP", "targetRoom": null,
 "reason": "Noise at night", "requestedBy": "Pedro Lima", "requestedAt": "2027-01-01T08:15:00Z",
 "decidedBy": null, "decidedAt": null, "remarks": null, "needsManager": false, "blocked": null}
```

- `blocked` is null, `OWN_REQUEST` or `NEEDS_MANAGER`. For a room-type change `amountMinor` is null and `targetRoom` is `{"id": "...", "number": "204", "building": "Main", "roomType": "Deluxe"}`; for a goodwill refund it is null.
- The rooms route returns `[{"roomTypeId", "name", "priceMinor", "maxGuests", "rooms": [{"id", "number", "building"}]}]`.
- The room-type preview returns the `roomChange` object below.
- `/manage` and the check-out preview gain `goodwillMinor` only.

`GET /approvals/{id}` is the row plus three fields. For an open request, one of `goodwill` and `roomChange` is filled and the other is null; for a decided or closed one, all three are null:

```json
{"goodwill": {"lowersBalanceMinor": 2000, "refundCardMinor": 3000, "refundDeskMinor": 0, "balanceMinor": 0},
 "roomChange": {"oldRoomType": "Standard", "newRoomType": "Deluxe", "oldTotalMinor": 40000,
   "differenceMinor": 15000, "amounts": {"totalMinor": 55000, "balanceMinor": 15000,
   "refundCardMinor": 0, "refundDeskMinor": 0}},
 "problem": null}
```

A request that no longer works still answers 200: `problem` holds the error code that approving would give, such as `ROOM_TAKEN`, and both objects are null. It can still be rejected.

Booking details gain `goodwillMinor`, `goodwillMaxMinor` and `approvalRequests`, newest first:

```json
{"id": "...", "type": "GOODWILL_REFUND", "status": "PENDING", "amountMinor": 5000, "targetRoom": null,
 "reason": "Noise at night", "requestedBy": "Pedro Lima", "requestedAt": "2027-01-01T08:15:00Z",
 "decidedBy": null, "decidedAt": null, "remarks": null, "canWithdraw": true, "canDecide": false}
```

| Error | Status | The screen says |
| --- | --- | --- |
| `REQUEST_ALREADY_OPEN` | 409 | A request of this kind is already waiting |
| `REQUEST_CHANGED` | 409 | Someone decided or withdrew it; the list reloads |
| `GOODWILL_TOO_LARGE` | 409 | More than can be given back, with the maximum |
| `OWN_REQUEST`, `NEEDS_MANAGER` | 403 | Why this person cannot decide |
| `AMOUNTS_CHANGED` | 409 | The price changed; shows the new amounts |
| `ROOM_TAKEN`, `ROOM_NOT_ASSIGNABLE`, `ROOM_UNAVAILABLE`, `TOO_MANY_GUESTS` | as today | The room or type no longer works; the request stays open |
| `BOOKING_CHANGED` | 409 | The booking or the wanted room changed: reload and try again. The booking may no longer be in a state for this |
| `CHECK_IN_DATE_PASSED`, `CHECK_OUT_DATE_REACHED` | 409 | The booking is no longer in a state for this |

### Security model

- **S1 who may do what:** yes, AC-1, 4, 5, 6, 12. The role, branch and requester come from the session.
- **S2 sign-in:** no change. A role change already ends sessions (Spec 12).
- **S3 input:** yes, AC-1, 2, 11. `@StorableText`, length limits, unknown room 404 or 409.
- **S4 browser:** yes, AC-6. The existing CSRF check covers the new routes; a test sends each without the token and gets 403.
- **S5 money:** yes, AC-2, 7, 8, 10, 13, 21.
- **S6 two people at once:** yes, AC-3, 13, 24.
- **S7 files:** no, there are none.
- **S8 other systems:** yes, AC-7, 25. Stripe is called with no transaction open.
- **S9 personal data:** yes, AC-15, 16.
- **S10 too much:** yes, AC-3, 18, and pages of 100 at most. No extra rate limit: staff only, one open request per kind.
- **S11 errors and log:** yes, AC-15.
- **S12 packages:** none added.
- **S13 AI:** no.

## Build plan

Merge the backend first.

- [x] Part 1, requests and goodwill refunds (backend)
  - [x] `V7`, `ApprovalService`, its controller, the notices, the audit entries and the guest email (satisfies AC-1 to AC-7, AC-11 to AC-16, AC-18)
  - [x] The kept amount in one place, used wherever the bill is compared with money held (satisfies AC-8, AC-9, AC-10, AC-17)
- [x] Part 2, room-type change (backend)
  - [x] Rooms, preview, request and approval (satisfies AC-19 to AC-27)
- [x] Part 3, Approvals page and goodwill (frontend)
  - [x] The section, the booking details, `/manage`, the bill and the dialogs (satisfies AC-28 to AC-32)
- [x] Part 4, room-type change (frontend)
  - [x] The dialog and the approval (satisfies AC-33, AC-34)
- [x] All parts: the commands and the test cases (satisfies AC-35)
- [x] After Part 4: a failed card refund on the guest page (satisfies AC-36)

Notes for the builder:

1. **Part 1.** `V7` for the notice type. `ApprovalService` and its controller in `reservations/`. Put the kept amount in one place (`ReservationService.keptMinor`) and use it wherever the bill is compared with money held: check-out, voids, stay changes, late card payments, payment labels, staff lists and details, and `/manage`. Approving returns `min(gift, held - new kept amount)` through `refundSparingFailed`, as `CheckOutService.afterVoid` does, then `settleDebt`. The unpaid limit (`CheckoutIntentService.activeUnpaid`) leaves out a booking whose money all went back as goodwill (AC-17). Any other booking with nothing left still counts, as Spec 03 AC-24 asks. Goodwill rows, their hand records and their split rests copy the request and approver. Lift the goodwill exclusion in `PaymentService.unsettled`; this replaces that part of Spec 08 AC-4.
2. **Part 2.** `PriceCalculator.change` keeps the old rate on every booked night, so give it a new rate from a date on; those nights still count as booked for taxes. `StayChangeService.save` must delete the changed night rows, flush, and insert them again, because `rate_minor` cannot be updated. Reuse `changeWithoutOpenPayment` and the transfer checks, which today assume the booked type. Lock in this order: reservation, request, rooms, then both types' nights with `lockNights`.
3. **Part 3**, then **Part 4.** Reuse the Supervisor section, and delete the Manager's own version and the sample requests.

## Assumptions

- The limit that counts is the one at the time of the request.
- Goodwill after check-out has no time limit.
- Goodwill still counts when the payment is later disputed. 3c confirms this.
- A Pending booking gets a room first, then a room-type change.
- Requests do not expire.

## Known limits

- There is no free upgrade. S02 says the price is adjusted. For a guest upgraded because of a fault, a goodwill refund of the difference takes it off the bill.
- An approved gift cannot be taken back. If the payment behind it turns out to be recorded by mistake, the gift still comes off the bill.
- An online payment that is open when a gift is approved is not closed, as with a voided charge. If the guest then pays too much, the rest goes back at check-out.
- Where a gift uses money that an older failed refund still waits for, that part goes back through the failed refund, without the approval on its row.
- A move back after a wrong approval is a second request at today's price, not at the old one.
- With one person on shift, a request waits for someone else, also at night.
- The dashboard cards with approval counts stay sample data until Phase 4.

## Open decisions

None.
