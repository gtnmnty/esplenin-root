# Spec 09 — Desk money (Phase 2c)

Status: Implemented
Scope items: 28 (the rest), 32; voiding charges from 38; the charges email of 11
Date: 2026-12-29

This is the third of five Phase 2 parts: 2a queue and rooms, 2b stay, 2c desk money, 2d staff bookings, 2e changes.

## What we are building

Staff add charges to a guest's bill, and a Supervisor can void a wrong one. Staff record bank transfers with a private receipt, and can take any desk payment before the guest arrives. A Supervisor can correct a wrong payment or refund record. The guest sees the charges on `/manage` and gets them by email at check-out.

Five parts, each on its own branch: three backend, then two frontend (see "How to build it").

### What moved between phases

| Item | Was in | Now in |
| --- | --- | --- |
| Voiding a charge (part of Scope 38) | Phase 3 | 2c |
| Voiding invoices, the Supervisor's "Charges" page | Phase 3 | Phase 3 |
| Cash and external card payments after check-in, their refunds, settling debts | 2c | 2b (Spec 07) |
| Recording a failed card refund as returned by hand | 2c | Spec 08 |

This replaces the sentence in Spec 06 that a wrong charge cannot be corrected until Phase 3.

## Language we agreed on

- **Charge**: an extra on the bill, with a type, a description, a quantity and a unit price. Added only between check-in and check-out, never edited.
- **Bill**: room total plus the charges that count, with their tax. The balance is the bill minus the money held: net paid, less the refunds that still wait. It is a live view, not the invoice PDF (Phase 5).
- **Bank transfer**: money that staff have already seen arrive. It counts as paid at once. There is no verify step and no "bank transfer to verify" alert: S03 and S04 mention one, but S08 and the schema say settled at once.
- **Receipt photo**: the guest's proof of the transfer, uploaded by staff as a private file. Not the receipt the hotel gives the guest (Phase 5).
- **Correction**: the record was wrong and no money moved. A **refund** is money that really goes back to the guest.

A charge **counts** while it is not voided.

## Decisions made

All by the owner on 2026-12-29, in the `/architect` session. A second reader then checked the spec against the code; decisions 1 to 3 were changed and 7 and 8 added after it, on the same day. Four more readers checked those changes; what they found is worked into the criteria and the build steps.

1. **Tax of a charge.** The branch's active percentage rules with `applies_to` `EXTRAS` or `ALL` apply, by the branch's date on the day the charge is added. Each rule's code, name, rate and amount are copied onto the charge, in a new column `tax_lines`. Tax on top of the price also goes into `tax_minor` and raises the bill. Tax inside the price is only shown. Fixed taxes are skipped. Reason: the balance adds `tax_minor`, so an inclusive tax stored there would be paid twice. The database blocks later edits of a charge and a rule can change, so what the Phase 5 invoice needs must be stored now, for each tax.
2. **Voiding a charge comes forward from Phase 3.** Supervisor or higher, with a reason, also after check-out. Reason: check-out is refused while money is owed, so a typing mistake could otherwise stop a guest from leaving. Found later, it would leave a debt that blocks the guest at every branch and that nobody can remove.
3. **Correcting a payment or refund record.** Supervisor or higher, with a reason, and never the employee who recorded it, whatever the role. It also works after check-out and on closed bookings, within AC-17. Reason: whoever takes the cash could otherwise erase the record of it. A wrong payment found late can erase a guest's debt, or promise the guest money that was never paid.
4. **Receipts go through Spring Boot**, in the request that records the payment. The server's limit is 5 MB (S07). The page keeps each file under 2 MB. Reason: the type is checked before the file is stored, no payment can exist without its receipt, and the content policy does not change. Vercel limits request bodies to 4.5 MB in Functions and 4 MB in Routing Middleware, documents no limit for plain rewrites, and our forwarding there is not built yet.
5. **One charges email, at check-out**, not one for each charge. This changes TC-032-01. The guest can follow the charges on `/manage` before that.
6. **Two leftovers of Spec 08 stay in 2c:** the email to the guest about a card refund returned by hand (AC-20), and the notice about a double refund (AC-21).
7. **A transfer that arrived is always recorded**, also when it is more than the balance or the booking is closed. What is not owed becomes a waiting refund at once. Transfers only: the desk can refuse cash or a card, but not money that is already in the bank. Reason: the hotel would otherwise hold money that the app does not know.
8. **One transfer counts once on a booking.** A reference that a counted transfer of the same booking has is refused. Another booking may have it, because one transfer can pay for two rooms.
9. **The booking history shows the bill**, not only the room total. This changes Spec 05 AC-13. Reason: `/history` and `/manage` would otherwise show two totals for one stay.

## Where every value comes from

| Value | Source | Status |
| --- | --- | --- |
| Charge type, description, quantity, unit price | Typed by staff. The type is one of `FolioChargeType` | Decided |
| Amount of a charge | Quantity × unit price, worked out by the server | Decided |
| Tax of a charge | `tax_rules`, as in decision 1, rounded half up for each rule. `tax_minor` is the sum of the lines on top | Decided |
| Tax names on the bill | `folio_charges.tax_lines` | Decided |
| Balance | The bill − the money held (`PaymentService.held`), never below 0. A waiting refund counts as returned already, or a guest whose surplus still waits could leave owing money. A closed booking owes 0 | Decided |
| Payment status | The same formula as today, with the bill in place of the room total. It keeps using net paid | Decided |
| Payment amount and reference | Typed by staff. Cash and external card: at most the balance. Transfer: any amount above 0 | Decided |
| Surplus of a transfer | Its amount minus the balance before it, all of it on a closed booking. Only this is refunded, from this transfer | Decided |
| Refund after a void | After check-out only: what is held above the new bill, at most the voided charge with its tax. A card refund that failed before stays a case of its own | Decided |
| Refund reason of a surplus | On a closed booking the reason it closed with, as for a late card payment, else `BOOKING_MODIFIED` | Decided |
| Debt after check-out | The balance. `outstanding_balances.amount_minor` is the amount owed when the row was made, at check-out or by a later correction, and never changes | Decided |
| Receipt | The uploaded file. Only its Cloudinary id is stored, in `proof_public_id`. It includes the file type, which a timed link needs | Decided |
| Receipts folder | `app.cloudinary.receipts-folder` (exists) | Decided |
| File limits | 5 MB on the server (S07), 2 MB on the page | Decided |
| Life of a receipt link | New setting, 5 minutes. No document gives a number | Assumed |
| Time limit for Cloudinary | New setting, 10 seconds to connect and 10 for the answer. Closing the guest's online payment can take about 60 of the 90 seconds the page waits | Assumed |
| Largest quantity, largest charge | New settings, 99 and 99,999,999 minor units | Assumed |
| Who added, voided, recorded or corrected | The signed-in employee | Decided |
| "Today" | Injected `Clock` in the branch timezone | Decided |
| Who gets the double refund notice | As for `REFUND_FAILED`: the branch, and the active Super Admins | Decided |

## Acceptance criteria

AC-25 to AC-28 were added after the check of this spec, so they sit out of order. AC-29 was added after the audit of parts 2, 3 and 5 (`reports/20-transfers-and-corrections-audit.md`, M-2), decided by the owner on 2026-12-29.

### Charges

- AC-1: All four roles can add a charge in their own branch, a Super Admin in any. Signed out gets 401, another branch's booking 404.
- AC-2: A charge is accepted only between check-in and check-out, otherwise 409. A zero or negative price, a missing description, or a value over the limits gets 400.
- AC-3: Two waters at ₱50 with 12% VAT inside raise the bill by ₱100.00 and show VAT 12%, ₱10.71. With 10% on top they raise it by ₱110.00. With several rules each tax is shown by its name. Fixed taxes are skipped. A rule renamed or ended later changes no charge.
- AC-4: A charge needs an idempotency key, otherwise 400. The same request sent twice saves one charge, also when both come at once or the repeat comes after check-out. Type, description, quantity and unit price are compared. The same key with other content, for another booking, or for a charge voided since gets 409 `IDEMPOTENCY_KEY_REUSED`. The page keeps the key as it does for payments: the same content keeps its key until it is saved, also after a lost answer or a closed dialog. `FOLIO_CHARGE_ADDED` is audited.
- AC-5: A Supervisor or higher voids a charge with a reason, before or after check-out. A Receptionist gets 403. A second void gets 409. Staff still see the charge, and `FOLIO_CHARGE_VOIDED` is audited. After check-out the debt is worked out again: at 0 it becomes `SETTLED`. What the void frees above the new bill is refunded at once. Every void after check-out sends the guest the email of AC-9 with the new amounts, also with no refund and no charge left.
- AC-6: The staff rows and details, `/manage`, the online balance payment and check-out all show the same balance, charges included. The payment status uses the bill, not only the room total. `/manage` lists the charges that count and the total with them, and `/history` shows the same total. After check-out it compares the money held with the bill, so a guest who paid for charges is never told that a refund failed or is on its way when none was due.
- AC-7: Check-out, early or not, keeps enough money for the charges and refunds only what is above the bill. A debt includes unpaid charges. A charge added while a surplus waits is still owed when the surplus goes back to a card; one that waits at the desk pays for the charge first (Spec 11 decision 9). A charge added or voided while the check-out dialog is open gives 409 with the new amounts. The dialog's total before and after are both the bill, so charges never look like a price rise.
- AC-8: Undo check-in gets 409 while a charge still counts.
- AC-9: Check-out sends one email when there are charges that count or a refund. It lists the charges by their type, quantity and amount, never the description that staff typed (owner, 2026-12-30: that text could carry a false link to an address nobody checked; `/manage` still shows it), the tax, paid, balance and any refund, card and desk money apart, and speaks of a refund only when there is one. With neither, check-out sends no email.

### Payments

- AC-10: Cash, external card and transfer payments also work before check-in, on Pending and Approved bookings. Cash and external card end with the check-in date in the branch, and are at most the balance. For transfers see AC-25.
- AC-11: A transfer needs a reference and a receipt. Without either it gets 400. It counts as paid at once.
- AC-12: Only real JPG, PNG and PDF files up to 5 MB are accepted. A renamed file of another type is refused.
- AC-13: A repeated request saves one payment. Every upload has its own random name. A request deletes only its own file, and only after it looked again, under the reservation lock, and found no payment that names it. If that look or the delete fails, the file stays. So a saved payment never loses its receipt and none is replaced. If Cloudinary does not answer or refuses the file, nothing is saved: 503 `RECEIPT_NOT_STORED`, and the page says so. Cash and external card payments still work.
- AC-14: Staff of the branch open a receipt through a link that stops working after 5 minutes. Another branch gets 404. The file's id and links never appear in logs or audit entries.
- AC-15: Waiting refunds of transfers appear in "Refunds to record", on the page too, and are recorded once, with a reference. The page calls them bank transfers and tells staff to send the money by bank transfer, never in cash.
- AC-16: Cancelling a booking paid in advance refunds everything. Staff and guest see card money and desk money apart. A corrected payment counts as never made: with no other payment, the closing email says that nothing was charged.
- AC-25: A transfer is recorded in every status and stage of a booking. What is above the balance, or all of it when nothing is owed, becomes a waiting refund in the same transaction, and staff get `REFUND_TO_RECORD`. The page shows that amount first and staff confirm it. If it changed meanwhile, the server answers 409 and saves nothing.
- AC-26: A transfer with the reference of a counted transfer of the same booking gets 409 `REFERENCE_ALREADY_USED`, ignoring upper and lower case and outer spaces, also when both are sent at once. After a correction the reference is free again. A repeat with the same idempotency key is still a success: method, amount and reference are compared, not the confirmed surplus and not the file, so the receipt saved first stays. References of refunds do not count here.
- AC-27: When Stripe refuses a balance as too small, the server answers 409 `AMOUNT_TOO_SMALL`, and `/manage/payment` says to pay it at the hotel, with no retry button. The checkout of a new booking keeps `PAYMENT_UNAVAILABLE`.
- AC-30: While a refund waits at the desk, such as the surplus of a transfer, the check-out, cancel and no-show dialogs name its amount apart from what they return themselves. `/manage` shows it as being refunded, also before check-in and during the stay. The cancellation, expiry and no-show emails count it too, as the check-out email does (owner, 2026-12-29).

### Corrections

- AC-17: A Supervisor or higher corrects a desk payment, with a reason. It becomes `CANCELED` and stays visible.
  - A waiting refund of the payment is canceled with it, on closed bookings too. With a finished one it gets 409 `REFUND_FINISHED`: correct that refund record first.
  - If money is then owed, waiting desk refunds of the booking's other payments are canceled too, newest first and only as far as needed. What is left of the last one becomes a new waiting refund. Only what is still missing is owed. Example: cash was recorded by mistake, then the real transfer arrived and became a surplus.
  - Before check-out the balance rises by that amount.
  - After check-out, for a pay-after-checkout guest, a debt is opened with the amount owed now (`BALANCE_RECORDED`), or the settled one is set back to `OPEN` (`BALANCE_REOPENED`). The email is blocked again and the Managers get `BALANCE_OUTSTANDING`. For any other guest the correction gets 409 `BALANCE_OWED` and saves nothing when money would then be owed.
  - An online card payment gets 409 `NOT_A_DESK_PAYMENT`, a payment corrected before 409 `BOOKING_CHANGED`. A Receptionist gets 403.
- AC-18: A refund record can be corrected in every status and stage of the booking. While the guest owes money, the refund pays that first (Spec 11 AC-41).
  - A refund of a desk payment returns to "Refunds to record", without its old employee, reference and date. The audit entry keeps who had recorded it.
  - A hand-recorded card refund becomes `CANCELED`, and the failed refund is open again and can be settled once more. If Stripe turns out to have paid it meanwhile, it shows as paid instead.
  - After check-out the debt is worked out again: at 0 it becomes `SETTLED`. Settling a failed refund is refused while nothing is due to the guest, that is, while the hotel holds no more than the bill. When a part is due, see AC-29. A card refund that fails after a correction works the debt out again too.
- AC-19: Two corrections at once: one succeeds, the other gets 409. `PAYMENT_CORRECTED` and `REFUND_CORRECTED` are audited with the employee, the amount and the reason, never the reference. Resending the old request of a corrected payment gets 409 `IDEMPOTENCY_KEY_REUSED`. For this code the page never says "try again": it says that this payment or charge was saved before and was corrected or voided since, and to press again only if it is a new one. Only that next press uses a new key.
- AC-28: Nobody corrects a payment or a refund they recorded themselves, not even a Super Admin: 403 `OWN_RECORD`. The server compares employee ids. Each payment and refund in the staff answer says whether the signed-in employee may correct it and, if not, why, and the page shows that. Voiding a charge has no such limit.
- AC-29: After check-out (since Spec 11 AC-39 also before it, on an open booking), a failed card refund that is larger than what the hotel holds above the bill is recorded for that part only. The page shows the part before staff confirm it, and "Refund again" is not offered. If the amount changed meanwhile, or was not confirmed, the server answers 409 `AMOUNTS_CHANGED` and saves nothing. The failed refund counts as settled. Example: ₱500 failed, then ₱200 cash was corrected, so ₱300 is recorded. Once that record is corrected, the part is due again.

### Left from Spec 08

- AC-20: The guest gets one email for each record of a failed card refund as returned by hand, so also when it is recorded again after a correction. A correction stops the email of that record if it is still waiting to be sent, and no other email of the booking.
- AC-21: When Stripe reports a refund whose money was also returned by hand, the branch and the active Super Admins get one notice, also when the event repeats. No money moves.

### Pages

- AC-22: The details show the charges, payments and refunds with their actions. An action the role may not use is off, with the reason.
- AC-23: The page shrinks a JPG or PNG over 2 MB. A PDF over 2 MB is refused with a message. Both happen before anything is sent.
- AC-24: One press sends one request. After a timeout or a lost connection the page says that the result is not known, and never sends again by itself. Dialogs work by keyboard, and all texts are in the message files. No guest data enters a URL.

## Assumptions

Listed in the plan the owner confirmed, not asked one by one.

- All charge types are taxed alike, damage too: the schema has no exemption for a type.
- A refund goes back the way it was paid. Cash paid in advance cannot be recorded as returned by transfer.
- A guest who overpaid online because a charge was voided, or a refund record was corrected, while they were paying gets the rest back at check-out.
- `/manage` does not list voided charges. Staff see them.
- A correction sends the guest no email, also when an earlier email said that money was returned or will be. Staff contact the guest.
- The waiting refund of a transfer's surplus sends the guest no email either, as for a late card payment today.
- The Supervisor's own "Charges" page stays on sample data until Phase 3.

## Known limits

- After check-out, a wrong payment of a guest who did not choose pay after checkout cannot be corrected when money would then be owed: S08 gives that guest no debt.
- A desk without a Supervisor on shift must wait for one to void a charge or correct a record. When the Supervisor made the record, a second one, a Manager or a Super Admin is needed.
- One transfer recorded on two bookings by mistake is not noticed.
- A file that no payment names can stay in Cloudinary: when the app stops between the upload and the save, when a delete fails, or when Cloudinary stores a file after the server stopped waiting. The log says that it happened, without the file's id.
- A staff page opened before the release keeps the old code until it is reloaded, so its "Refunds to record" fails at the first transfer refund.
- Receipts stay in Cloudinary until the data retention job exists. They hold personal data, so that job must delete them too.

## Open decisions

None blocks 2c.

- **A guest who leaves without paying** and did not choose pay after checkout cannot be checked out (S08), so the room stays Occupied. Open since Spec 07. Charges make it more likely: an unpaid minibar is enough. Owner, before production.
- **To try in Part 2:** whether the Cloudinary account can deliver PDFs. Some plans may block them. **In Part 1:** Stripe's answer to a very small PHP amount, with a test key.
- **To try in staging:** a 2 MB upload through Vercel. The page's limit can go up if larger files pass.

## Schema

Approved by the owner on 2026-12-29, in `hotel_schema_v4.1.md`:

- `V6`, `folio_charges.tax_lines` (jsonb, default an empty list), with the key names of `checkout_intents.quote`: `[{"code","name","rateBps","inclusive","taxMinor"}]`. A charge can never be edited, so these names stay. It replaces the column `included_tax_minor` of the first version of this spec.
- `V6`, `folio_charges.idempotency_key` (uuid, unique when set): a double click never charges twice.
- `V6`, notice type `REFUND_RETURNED_TWICE`, for AC-21.
- Audit actions `PAYMENT_CORRECTED`, `REFUND_CORRECTED` and `BALANCE_REOPENED` (plain strings, no migration).
- A corrected desk payment is `CANCELED`. The status and the `reason` column exist.

## How to build it

Every change locks the reservation first, as in Spec 07. Stripe and Cloudinary are called with no transaction open. Merge the backend parts before the frontend parts that call them, and **release all five together**: the old `/manage` misreads the money of a guest who paid for charges (AC-6), and one waiting transfer refund breaks the old "Refunds to record" page (AC-15).

1. Backend, `feature/32-folio-charges`: AC-1 to AC-9 and the API side of AC-27, with all of `V6`. A charge service in `billing/`, and the extras taxes in `branches/TaxRuleService`. Add `tax_lines` to the `jsonb` columns in `context/architecture.md`.
   - The bill replaces `total_minor` everywhere a balance, a payment status or the money to keep is worked out: `ManageBookingMapper.balanceMinor`, `Totals.label`, `CheckOutService`, `ReservationService.completeBalancePayment` (its `keepMinor`) and `DeskActionService.settleRefund`.
   - The balance uses the money held, not `netPaidMinor`: `ReservationService.balanceMinor`, `CheckOutService`, `ManageBookingService` and `StaffReservationService`.
   - The staff and manage answers carry the bill total next to the room total. In the check-out answer `previousTotalMinor` and `totalMinor` are both the bill. The history's `totalMinor` is the bill too (`ManageBookingMapper.toHistory`), with the charges read once for each page of results, so `/history` itself does not change.
   - Money above the bill at an on-time check-out or after a void has the refund reason `BOOKING_MODIFIED`, at an early check-out `EARLY_CHECKOUT`.
   - After a void, and for the surplus in part 2, call `PaymentService.refundSparingFailed` with the amount to return, never `refundAbove` with the bill: that would also return older overpayments and failed refunds. It leaves what an open failed refund still needs on its payment, or that refund could never be recorded or sent again (audit report 19, M-1).
   - The check-out refund email grows into the email of AC-9. Its subject and first line speak of a refund today: make them neutral, and show the refund sentence and `payment-lines` only when something is refunded. Its dedupe key must allow another one after each void, which also stops an older one still waiting.
   - `StripeClientGateway.call` maps Stripe's code `amount_too_small` where it catches `StripeException`, outside the circuit breaker, and for the balance payment only.
2. Backend, `feature/28-bank-transfers`: AC-10 to AC-16, AC-25, AC-26. Try the upload, the delete and the timed link with a real Cloudinary account first, with a PDF too. From here the app needs the four `CLOUDINARY_*` settings to start, in CI as well.
   - Bank transfers join `PaymentService.DESK_METHODS` and `DeskPaymentRequest.referenceFits`: a payment and its refund both need a reference, only the payment a receipt. Change the error texts that name only cash and external card, the email line "paid at the front desk", and the tests in `DeskPaymentTests` that keep transfers out. Raise Spring's limit for one file to 5 MB.
   - Keep this order: the branch (404), the file's real type and size (400), a first check without the lock, the upload, then `changeWithoutOpenPayment`, which checks again, closes an open Stripe payment, and checks once more under the lock before saving. The check reads the balance and the used references first and looks up the key last, as `requirePayable` does, so a twin saved in between counts as a repeat. A repeat found by the first check uploads nothing. Never upload inside `wanted` or `change`.
   - Of two requests with one key, the one that saves nothing deletes its own upload, although it answers with a success.
   - Set the Cloudinary library's `timeout`: it has no limit by default. Catch its `RuntimeException` as well as `IOException`, and never log the message. Upload, delete and link must use the same resource type and delivery type.
   - `PaymentService.wasCharged` must leave out a `CANCELED` desk payment (AC-16). Test it in part 3, where one can first exist.
3. Backend, `feature/28-correct-records`: AC-17 to AC-21, AC-28. The notice goes to the point in `RefundService.returnedAnotherWay` that only logs today.
   - Correcting a hand-recorded card refund must clear its `idempotency_key`, which is the failed refund's id, or that refund can never be settled again. The entity maps the column `updatable = false`, so Hibernate would skip the change without an error: make it updatable, and test it against the database.
   - When the failed refund has no Stripe id, look it up at Stripe first, with no transaction open, as recording it does. Without an answer nothing is saved (503). Clear the key and flush before saving what Stripe has. Take the locks in the same order as `DeskActionService.settleRefund`.
   - Correcting a refund of a desk payment sets it to `PENDING` and clears `recorded_by_id`, `external_reference` and `paid_at`. The reason goes to the audit entry.
   - When a waiting refund is canceled and a smaller one saved, flush the cancel first: Hibernate sends inserts before updates, and `check_refund` would refuse the new one.
   - Reopening a debt clears `resolved_at`. `OutstandingBalanceService.open` always inserts, and there is one row for each reservation.
   - The email of AC-20 has the id of the new refund record in its dedupe key, and a correction stops it by that key: `cancelWaitingFor` would stop those of other refunds too.
4. Frontend, `feature/32-bill`: AC-27, the page parts of AC-1 and AC-4, and the charge parts of AC-5, AC-6, AC-7, AC-19, AC-22 and AC-24. In `manage-view.tsx`, `keptMinor` uses the bill total, and `refundingMinor` is what was paid minus what is held. `manage-view.tsx` and `booking-panel.tsx` pass the charges and the bill to `PriceBreakdown`, which already takes both. `manage-payment.tsx` handles `AMOUNT_TOO_SMALL`.
5. Frontend, `feature/28-transfers-and-corrections`: AC-23, and the page parts of AC-13 to AC-15, AC-19, AC-22, AC-24 to AC-26 and AC-28. Every place that treats "not cash" as card, or "not card" as cash, must name all three methods: `desk-api.ts`, `refunds.tsx`, `money-fields.tsx`, `action-dialog.tsx`, `action-state.ts`, `booking-panel.tsx`, the message files and `e2e/desk-mock.ts`. `lib/api.ts` must not set the JSON content type on a form with a file. The refund list must show a corrected refund as corrected, not as returned.

After each part, update `context/test-cases.md` (TC-028-02, TC-028-04 to -06, TC-011-02, TC-032-01 with the email at check-out, TC-032-02, and TC-038-01 for charges only) and `context/progress-tracker.md`.
