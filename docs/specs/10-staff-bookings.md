# Spec 10 — Staff bookings (Phase 2d)

Status: Implemented
Scope items: 22; the resend part of 33
Date: 2026-12-29

This is the fourth of five Phase 2 parts: 2a queue and rooms, 2b stay, 2c desk money, 2d staff bookings, 2e changes.

## What we are building

Staff enter a walk-in or phone booking in a "New reservation" dialog on the desk pages. The server prices it, checks the same rules as an online booking except the unpaid limit, and saves it at once as Pending. The guest gets the usual confirmation email with a private link. Staff can also send any guest a new link to their booking.

Three parts, each on its own branch: two backend, then one frontend (see "How to build it").

Invoice and receipt PDFs, the rest of Scope 33, stay in Phase 5.

## Language we agreed on

- **Staff booking**: a reservation that an employee enters. It is saved at once as `PENDING`, with the employee in `created_by_id`. It uses no email code, no checkout intent and no Stripe call, and the limit of 2 unpaid reservations does not apply. The other rules still do: availability, the advance limit, the stay limit and the outstanding balance block.
- **Walk-in, Phone**: a label only (`source` = `WALK_IN` or `PHONE`), which staff pick in the dialog. Both follow the same rules. A walk-in is not forced to start today.
- **Payment option**: what the guest promised, not money taken. Full, Down payment and Pay after checkout set `required_payment_minor`, and only Pay after checkout lets the guest check out owing money. Staff record the money afterwards with the payment dialog (Spec 09 AC-10), or the guest pays online from the manage link.
- **Terms accepted**: the guest agreed verbally. The page sends only the tick; the server stores the time and the three current legal versions.
- **Resend**: a new manage link, sent to the address already on the booking. Links sent earlier keep working (schema section 7, "Guest access without accounts", rule 4). It does not change the address.

## Decisions made

All by the owner on 2026-12-29, in the `/architect` session.

1. **One guest number**, as online: `adults = guests`, `children = 0`. This replaces the sentence in Spec 01 that children are added when staff bookings are built. Reason: no document defines a child's age, S04 page 13 lists one field, and online and desk bookings would otherwise price the same family differently. The cost stays the one Spec 01 names: a tax with `exempt_children` still counts children.
2. **The resend has its own text**, "Here is a new link to your booking", with the reservation number and the link. Reason: the confirmation email says that the booking is pending until the hotel confirms it, which is false after approval. The resend is allowed in every status while a manage link can still work. There is no cooldown: S08 has no number for it, and Spec 02 made the same call for the email code. Each resend is audited with the employee.
3. **No email correction in 2d.** Reason: no scope item lets staff edit guest details, so it would be a scope change, and an employee who can change the address and resend can send any guest's private link to an address of their choice. The dialog shows the address in a review step before saving. The way out of a wrong address is to cancel the booking and enter it again.

## Where every value comes from

| Value | Source | Status |
| --- | --- | --- |
| Name, email, phone, country, dates, room type, guest count, source, payment option, terms tick | Typed by staff | Decided |
| Branch | The room type's branch. It must be the employee's own; any for a Super Admin | Decided |
| Nightly rates, taxes, total | `AvailabilityService.bookingQuote`, on the server when the booking is saved | Decided |
| Price shown in the dialog | The existing `GET /room-types/{id}/quote` | Decided |
| Room types and themes offered | The existing `GET /availability` for the branch and dates | Decided |
| Amount due up front | The total, the quote's down payment, or 0 | Decided |
| Which options are offered | Branch settings (`downPaymentBps`, `allowPayAfterCheckout`) | Decided |
| Advance and stay limits | Branch settings, as online | Decided |
| Balance block | `OutstandingBalanceService.requireNoOpenBalance` | Decided |
| Legal versions and acceptance time | The current versions from `LegalDocumentService`, and the injected `Clock` | Decided |
| Reservation number | `ReservationNumbers.next` | Decided |
| `created_by_id` and the audit actor | The signed-in employee | Decided |
| Guest locale | `en`, as online today | Assumed |
| Manage link and its expiry | `ManageTokenService`: the end of the check-out date plus 30 days, in the branch timezone | Decided |
| Resend address | `reservations.guest_email` | Decided |
| Whether the resend is offered | A flag in the staff details answer, worked out by the server | Decided |

## Acceptance criteria

### Create

`POST /api/v1/staff/reservations`

- AC-1: All four roles create a booking in their own branch, a Super Admin in any. Signed out gets 401, a room type of another branch 404.
- AC-2: The booking is saved at once as `PENDING` with the sent source (`WALK_IN` or `PHONE`), the employee in `created_by_id`, no room, and its nights and tax lines. No checkout intent and no payment row is made, and Stripe is not called: it works while Stripe is down. The answer is the staff details of the new booking.
- AC-3: The server works out every amount; the request carries none. Full sets the amount due to the total, Down payment to the quote's down payment, Pay after checkout to 0. An option the branch does not offer gets 409 `PAYMENT_OPTION_NOT_OFFERED`.
- AC-4: The stay rules of an online booking apply with the same errors: check-in in the past or beyond the advance limit, too many nights, too many guests, an inactive branch, room type or theme. A full night gets 409 `ROOM_UNAVAILABLE`, saves nothing and claims no night. Of two bookings for the last room at once, one succeeds.
- AC-5: An open outstanding balance under the email, at any branch, in any letter case, gets 409 `OUTSTANDING_BALANCE` and saves no booking. The refusal is audited as `BOOKING_REFUSED` with the employee and the room type, without the address. The balance is checked last, so a request that cannot be saved for another reason never tells whether the address owes money (security fix, 2026-12-30).
- AC-6: An email with 2 active unpaid reservations still gets a staff booking with Pay after checkout.
- AC-7: Without the terms tick the request gets 400. With it, the booking stores the time and the three current legal versions. With no published version it gets 503 `BOOKING_UNAVAILABLE`.
- AC-8: Name and email are required, phone (E.164) and country optional, guests at least 1, with the limits of the online form. Source `ONLINE` gets 400. The email is trimmed and lower-cased.
- AC-9: The request needs an idempotency key, otherwise 400. The same request twice, also at once, saves one booking and answers with it. The same key with another email, room type, dates, guest count, option or source gets 409 `IDEMPOTENCY_KEY_REUSED`.
- AC-10: `RESERVATION_CREATED` is audited with the employee. The guest gets the confirmation email, which does not hold the guest's name: the desk types the name and the address, so the name could carry any text to anyone (security fix, 2026-12-30; it holds for every email to a guest). Its link opens `/manage`, where the guest can cancel and pay online. The branch gets `NEW_BOOKING`. No marketing consent is stored. The booking shows in the Pending queue and the search, and can be assigned, paid at the desk and cancelled.

### Resend

`POST /api/v1/staff/reservations/{id}/resend-confirmation`

- AC-11: All four roles in their own branch, a Super Admin in any. Signed out gets 401, another branch's booking 404.
- AC-12: Each call queues one email to the booking's address with a new manage link, in every status. A resend replaces the one that still waits to be sent, so a booking has at most one waiting email of this kind (security fix, 2026-12-30). Its text is true in every status. Links sent earlier still open the booking.
- AC-13: It gets 409 `CONFIRMATION_NOT_AVAILABLE` when the link's life is over (30 days after check-out), when the booking was saved as cancelled because the room was gone, and when the guest is anonymized. Nothing is sent.
- AC-14: `CONFIRMATION_RESENT` is audited with the employee. The token and the address appear in no log, audit entry or answer.

### Pages

- AC-15: "New reservation" on the dashboard and in Reservations opens the dialog for all four roles, with the fields of S04 page 13 plus Walk-in or Phone. It offers the room types and themes the guest site offers for those dates, shows the price breakdown from the server, and hides options the branch does not offer. A Super Admin books in the selected branch.
- AC-16: A review step shows the stay, the price, the option and "Confirmation goes to" with the address. After saving, the dialog closes, the new booking's panel opens and the lists refresh. When the saved total or amount due differs from the review, a message says so with the saved amounts and stays until it is closed.
- AC-17: Each refusal has its own text and keeps the form's content: room gone, balance owed, option not offered, stay limits, booking unavailable.
- AC-18: The booking panel has "Resend confirmation email", with a confirm dialog that names the address. When the server says it is not available, the button is off with the reason.
- AC-19: One press sends one request. The same content keeps its key until it is saved. After a timeout the page says that the result is not known and never sends again by itself. The dialogs work by keyboard, all texts are in the four message files, and no guest data enters a URL.

## Assumptions

Listed in the plan the owner confirmed, not asked one by one.

- The advance and stay limits apply to staff bookings. "Not capped" in the schema (section 7, "Creating a reservation", rule 6) means the unpaid limit only.
- The email is required, as the schema says. A walk-in who gives none cannot be entered.
- Nothing forces a Full or Down payment booking to be paid before check-out. Check-out is refused while money is owed, as today.
- The balance block shows at save only. There is no lookup while typing: it would let staff probe any address. The text names no amount and no branch.
- A staff booking with nothing paid counts toward the guest's own online limit of 2 unpaid reservations, as the count works today.
- The desk's own bookings also raise `NEW_BOOKING`.
- No rate limit on either endpoint. Both need a signed-in employee and are audited, a refusal for an open balance too.
- Assigning a room stays its own step after the booking is saved.

## Open decisions

None blocks 2d.

- **Staff cannot correct a guest's email.** A wrong address means cancel and enter again. Owner, with 2e Changes.
- **A walk-in after midnight** cannot book the night that just ended: check-in starts from today's date in the branch. Owner, before production.

## Schema

No migration. `reservations.source`, `created_by_id` and `idempotency_key` exist, and email templates and audit actions have no CHECK constraint. New audit action `CONFIRMATION_RESENT` (a plain string) and one new `EmailTemplate`.

## How to build it

Merge the backend parts before the frontend part that calls them.

1. Backend, `feature/22-staff-bookings`: AC-1 to AC-10.
   - `ReservationService` gets a staff create beside `createOnline`. Its private `save` takes the booking details, the source and the employee in place of a checkout intent, so both paths write the same rows.
   - The option check and the balance check of `CheckoutIntentService.requireGuestRules` are shared; the unpaid limit stays with the online path.
   - `LegalDocumentService` gets a public read of the three current version ids.
   - The check order follows Spec 02: stay rules and availability, payment option, outstanding balance, legal versions. A repeat of a key answers before any check.
   - The staff details answer gains the resend flag, false until part 2.
2. Backend, `feature/33-resend-confirmation`: AC-11 to AC-14. The new email's dedupe key carries the id of the new token, so every resend is sent. Its expiry is the token's, as for the confirmation email.
3. Frontend, `feature/22-staff-bookings`: AC-15 to AC-19. Reuse the field rules of `features/booking/book-form.tsx` and the price view. The header button in `features/front-desk/sections/common.tsx` and the one in `sections/reservations.tsx` open the dialog. New `e2e/desk-new-booking.spec.ts` with a mocked API, and the new routes in `e2e/desk-mock.ts`.

After each part, update `context/test-cases.md` (TC-022-02, TC-022-03, TC-009-06 and TC-008-14 for staff bookings, and TC-033-01 for the resend only) and `context/progress-tracker.md`.
