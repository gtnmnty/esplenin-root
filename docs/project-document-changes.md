# Changes to the project document, for approval

Date: 2027-01-02. Status: waiting for the owner. Nothing in this list is applied yet.

File: `Esplenin_Hotel_Project_Docs_v0.4.docx`. "Replace" changes only the quoted words and leaves the rest of the line. To refuse a change, name its number.

## A. New rules from 2027-01-02

These change what the app will do. Phase 3c builds them.

**1. S02, Scope 30** (replace)

- Old: A guest can only check out with a balance owed if they chose pay after checkout
- New: A guest can only check out with a balance owed if they chose pay after checkout, or if a Supervisor or higher allows it (Scope 64)

**2. S02, Supervisor, new item** (add after)

- After: 63.Correct the guest email of an open walk-in or phone reservation, with a reason
- New: 64.Check out a guest who still owes money, whatever the payment option, with a reason. What is unpaid becomes an outstanding balance

**3. S02, Branch Manager** (replace)

- Old: Same scope as Supervisor: (38 to 44, 63, and everything the Supervisor inherits)
- New: Same scope as Supervisor: (38 to 44, 63, 64, and everything the Supervisor inherits)

**4. S03, Payment system** (replace)

- Old: Only pay-after-checkout guests can check out with a balance owed.
- New: Only pay-after-checkout guests can check out with a balance owed, unless a Supervisor or higher allows it with a reason.

**5. S03, Payment system** (replace)

- Old: Chargeback tracking: disputes on Stripe payments are recorded and managers are notified.
- New: Chargeback tracking: disputes on Stripe payments are recorded and managers are notified. If the hotel loses the dispute of a guest who stayed, the unpaid amount becomes an outstanding balance.

**6. S04, page 13** (replace)

- Old: Check-out is blocked with a balance owed, unless the guest chose pay after checkout (then the balance is recorded as outstanding)
- New: Check-out is blocked with a balance owed, unless the guest chose pay after checkout or a Supervisor or higher allows it with a reason (then the balance is recorded as outstanding)

**7. S08, Money flow** (replace)

- Old: For a pay-after-checkout guest at checkout, it becomes an outstanding balance
- New: What is still owed at check-out becomes an outstanding balance (pay after checkout, or allowed by a Supervisor or higher)

**8. S08, Refund rules** (replace)

- Old: Chargebacks happen only on Stripe payments. External card payments are disputed outside the system
- New: Chargebacks happen only on Stripe payments. External card payments are disputed outside the system. While a dispute is open, no outstanding balance is created for it. If the hotel loses and the guest stayed, what is then unpaid becomes an outstanding balance. If the hotel wins, what the guest is still owed is refunded automatically

**9. S08, Payment options** (replace)

- Old: A guest can only check out with a balance owed if they chose pay after checkout
- New: A guest can only check out with a balance owed if they chose pay after checkout, or if a Supervisor or higher allows it with a reason. The room goes into Cleaning as with every check-out

## B. Approvals (Spec 13, decisions 1, 3 and 6)

Already built.

**10. S08, Money flow (decision 1)** (replace)

- Old: Difference = net paid minus (new room total + charges)
- New: Difference = money held minus the kept amount. Money held = net paid minus refunds still waiting. Kept amount = new room total + charges - approved goodwill refunds, never below 0

**11. S08, Refund rules (decisions 1 and 3)** (replace)

- Old: Goodwill refunds (refunds outside these rules) are approved by a Supervisor up to the branch's refund limit. Above it: Branch Manager or Super Admin. A request is never decided by the employee who made it
- New: Goodwill refunds (refunds outside these rules) are approved by a Supervisor up to the branch's refund limit. The limit counts the whole booking: goodwill already approved plus the new request. Above it: Branch Manager or Super Admin. A request is never decided by the employee who made it. An approved goodwill refund first lowers what the guest owes, and only the rest is paid back. It never becomes a debt

**12. S04, page 15 (decision 6)** (replace)

- Old: Approvals: refunds above the Supervisor limit, Buttons: Approve, Reject (remarks required)
- New: Approvals: the same list as the Supervisor (goodwill refunds and room type changes, page 14). A Branch Manager also decides refunds above the Supervisor limit. Buttons: Approve, Reject (remarks required)

## C. Guest pages

Already built.

**13. S04, page 4** (add after)

- After: Main guest: Full name, Email, Phone, Country
- New: Phone: one field, typed with + and the country code

**14. S04, page 4** (replace)

- Old: Outstanding balance check (on email entry): shows "You have an unpaid balance from a previous stay. Please settle it before booking." and disables the button
- New: Outstanding balance check (when the form is sent, not on email entry): shows "This email address cannot book online right now. Please contact the hotel." The text does not say that someone owes money, because the email is not confirmed yet

**15. S04, page 4** (replace)

- Old: Active unpaid reservation limit: if the email already has 2 active unpaid reservations, pay after checkout is disabled with a message
- New: Active unpaid reservation limit (when the form is sent): if the email already has 2 active unpaid reservations, pay after checkout is refused with a message

**16. S04, page 6** (replace)

- Old: When the reservation exists, the page redirects to the private link (/manage/[token]). The confirmation view then shows:
- New: When the reservation exists, the page opens the private link (/manage#token=). The confirmation page itself shows no booking summary. The manage page then shows:

**17. S04, page 7 title** (replace)

- Old: 7. Manage Booking Page (/manage/[token])
- New: 7. Manage Booking Page (/manage#token=, the token stays in the browser part of the address so no server logs it)

**18. S04, page 7** (replace)

- Old: Actions (while Pending or Approved and before check-in):
- New: Actions (while Pending or Approved; Cancel only before check-in, paying the balance until check-out):

**19. S04, page 7** (replace)

- Old: Pay remaining balance (card)
- New: Pay remaining balance (card, the full balance): opens /manage/payment

## D. Staff and admin pages

**20. S02, Scope 35** (replace)

- Old: for any date
- New: for today or a later date

**21. S03, Front desk** (replace)

- Old: Room status board for any date.
- New: Room status board for today or a later date.

**22. S04, page 13** (replace)

- Old: Date picker (today by default)
- New: Date picker (today by default, no past dates)

**23. S04, page 13, Record Payment** (replace)

- Old: Card details are never typed into this form.
- New: Card details are never typed into this form. Cash and external card cannot be more than the balance owed. A bank transfer that arrived is always recorded, and what is not owed becomes a waiting refund.

**24. S02, Scope 55** (replace)

- Old: Closing a branch cancels its future reservations and refunds everything paid, and is refused while guests are checked in
- New: Closing a branch cancels its future reservations, refunds everything paid and emails each guest, and is refused while guests are checked in

**25. S04, page 16** (replace)

- Old: Closing a branch cancels its future reservations and refunds everything paid automatically.
- New: Closing a branch cancels its future reservations, refunds everything paid automatically and emails each guest.

**26. S08, Refund rules** (replace)

- Old: Branch closure: future reservations are cancelled automatically (reason: branch closed) and everything paid is refunded.
- New: Branch closure: future reservations are cancelled automatically (reason: branch closed), everything paid is refunded and each guest gets an email.

**27. S04, page 16** (replace)

- Old: KPI cards (Total revenue, Occupancy, Reservations, Average rating)
- New: KPI cards (Total revenue with one total for each currency, Occupancy, Reservations, Average rating)

**28. S04, page 16** (replace)

- Old: Button: Publish new version (version number, effective date, text)
- New: Button: Publish new version (version number, effective date, text). The version must be higher than the live one, and the date is today or later

## E. Payment status, limits and jobs

Already built. The numbers were compared with `application.yaml` and the specs on 2027-01-02.

**29. S03, Payment system** (replace)

- Old: Payment status: Processing, Unpaid, Partially Paid, Paid, Refunded.
- New: Payment status: Processing, Unpaid, Partially Paid, Paid, Partially Refunded, Refunded.

**30. S08, Payment status** (replace)

- Old: Unpaid, Partially Paid, Paid, Refunded
- New: Unpaid, Partially Paid, Paid, Partially Refunded, Refunded

**31. S08, Default values, new lines** (add after)

- After: No-show job: every 15 minutes
- New: Starting a booking: at most 3 per 15 minutes per email, and 10 per 15 minutes per IP
- New: Entering an email code: at most 10 tries per 15 minutes for one IP and email together
- New: Starting a card payment: at most 10 per 15 minutes per IP
- New: Wrong manage links: at most 10 per 15 minutes per IP
- New: Confirmation page: asks every 2 seconds, for 60 seconds, then says that it is still waiting
- New: Stripe calls: 5 seconds to connect, 15 seconds to answer, 2 retries
- New: Refund job: every 30 seconds. Open payment job: every 5 minutes. Checkout intent cleanup: every hour

**32. S10, Background jobs** (replace)

- Old: Checkout intent cleanup job: once a day. Deletes intents that are completed or older than 24 hours
- New: Checkout intent cleanup job: every hour. Deletes intents completed more than 1 hour ago or created more than 24 hours ago

**33. S10, Background jobs, new lines** (add after)

- After: Checkout intent cleanup job: once a day. Deletes intents that are completed or older than 24 hours
- New: Refund job: every 30 seconds. Sends card refunds that Stripe does not have yet
- New: Open payment job: every 5 minutes. Closes or refunds the open card payments of cancelled and no-show bookings

## F. Phases in S14

S14 is locked, so approving this group also unlocks these three lines.

**34. S14, Phase 1** (replace)

- Old: manage booking, cancellation and automatic refunds
- New: manage booking, cancellation and automatic refunds, pay after checkout (Scope 9), booking history (Scope 13), paying the balance online (Scope 15)

**35. S14, Phase 4** (replace)

- Old: daily summary (Scope 43), PDF reports
- New: daily summary (Scope 43), PDF reports, data retention job

**36. S14, Phase 5** (replace)

- Old: emails, analytics, accessibility
- New: emails, reviews (Scope 18), analytics, accessibility

## G. Schema file, text only

File: `hotel_schema_v4.1.md`. It repeats the old check-out rule, and it also changes only with your go. Items 37 to 41 change no table, column or constraint; the new column is in group H.

**37. Table 33, `outstanding_balances`** (replace)

- Old: Unpaid money owed after a guest checked out, which is only possible for pay-after-checkout bookings.
- New: Unpaid money owed after a guest checked out: a pay-after-checkout booking, a check-out that a Supervisor or higher allowed, or a lost chargeback.

**38. Changing a booking** (replace)

- Old: For a pay-after-checkout guest at check-out it becomes an outstanding balance.
- New: What is still owed at check-out becomes an outstanding balance.

**39. Down payments, rule 6** (replace)

- Old: Only `PAY_AFTER_CHECKOUT` reservations may be checked out with a balance owed.
- New: Only `PAY_AFTER_CHECKOUT` reservations may be checked out with a balance owed, unless a Supervisor or higher allows it with a reason.

**40. Outstanding balances, rule 1** (replace)

- Old: When a `PAY_AFTER_CHECKOUT` reservation is checked out with a balance owed, insert
- New: When a reservation is checked out with a balance owed, insert

**41. Chargebacks, rule 2** (replace)

- Old: `LOST` sets it to `CHARGED_BACK`.
- New: `LOST` sets it to `CHARGED_BACK`, or back to `SUCCEEDED` when only a part of it was lost. Then what the guest is still owed is refunded. If the guest has checked out and now owes money, insert or reopen the `outstanding_balances` row.

## H. Disputes and debts (Spec 14, approved 2027-01-02)

You approved the new column with the plan of Phase 3c. The sentences wait for your go like the rest. Items 42 to 44 are for the project document, the others for `hotel_schema_v4.1.md`.

**42. S02, Scope 15** (replace)

- Old: Pay the remaining balance online
- New: Pay the remaining balance online, also an outstanding balance after checkout

**43. S03, outstanding balance** (replace)

- Old: If a stayed guest leaves with a balance owed, an outstanding balance is recorded under their email and blocks new bookings until paid or written off.
- New: If a stayed guest leaves with a balance owed, an outstanding balance is recorded under their email and blocks new bookings until paid or written off. The guest gets an email with the amount and a private link to pay by card.

**44. S08, limits** (replace)

- Old: Manage link: valid until 30 days after checkout.
- New: Manage link: valid until 30 days after checkout. The link in an outstanding balance email: 30 days from the email.

**45. Table 25, `payment_disputes`** (replace)

- Old: The payment's status is `DISPUTED` while the dispute is open, returns to `SUCCEEDED` if you win, and becomes `CHARGED_BACK` if you lose.
- New: The payment's status is `DISPUTED` while the dispute is open, returns to `SUCCEEDED` if you win, and becomes `CHARGED_BACK` if you lose. If only a part was lost it returns to `SUCCEEDED`, and the lost part is read from this table.

**46. Refunds, rule 2, net paid** (replace)

- Old: Net paid is succeeded payments minus succeeded refunds, ignoring `DISPUTED` and `CHARGED_BACK` payments together with the refunds made against them.
- New: Net paid is payments that went through minus succeeded refunds, minus what lost disputes took. Money under an open dispute still counts as paid.

**47. Chargebacks, rule 3** (replace)

- Old: Net paid ignores `DISPUTED` and `CHARGED_BACK` payments when calculating the balance.
- New: Money under an open dispute counts as paid and cannot be refunded. What a lost dispute took does not count as paid.

**48. Down payments, rule 6, the balance** (replace)

- Old: non-voided folio charges - approved goodwill (never below 0) - net paid.
- New: non-voided folio charges - approved goodwill (never below 0) - written-off amount - net paid, never below 0.

**49. Notification types** (replace)

- Old: `DISPUTE_OPENED`, `DATA_REQUEST_RECEIVED`
- New: `DISPUTE_OPENED`, `DISPUTE_CLOSED`, `DATA_REQUEST_RECEIVED`

**50. Payment status shown** (replace)

- Old: Derived from `payments`, ignoring `DISPUTED` and `CHARGED_BACK` rows.
- New: Derived from `payments`, without what lost disputes took.

**51. Table 33, `outstanding_balances`, new column** (add after)

- After: | `write_off_reason` | varchar(255) | No | Required for a write-off. |
- New: | `written_off_minor` | bigint | Yes | Default 0. `CHECK (>= 0)`. What was written off so far. The guest never owes it again, and it is never refunded. |

**52. Changes at the top of the file** (add after)

- After: - `V8` (Spec 13, approved 2027-01-01): `INDEX (reservation_id, created_at)` on `approval_requests`.
- New: - `V9` (Spec 14, approved 2027-01-02): `outstanding_balances.written_off_minor`. `V10` (Spec 14): the notification type `DISPUTE_CLOSED`.
