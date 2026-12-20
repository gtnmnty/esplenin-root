# Legal Text Draft

Status: Draft, waiting for the owner. Needed before Phase 1b.

Text for the three sections of `/legal/[doc]` that still show "To be supplied by the owner". Facts come from S02, S07, S08 and the retention table in `hotel_schema_v4.1.md`. Anything in **[brackets]** is not in the docs and only the owner can decide it.

This is a draft, not legal advice. Have a lawyer read it before any real guest uses the site.

## terms.other — Other terms

**House rules.** Bring a valid ID: we check it before you check in. Check-in and check-out times are shown with your booking. Please follow the safety instructions at the hotel. **[Smoking, pets, visitors and quiet hours: your rules]**

**Damage.** **[Decide: do guests pay for damage they cause, and how is it charged?]**

**Unpaid balances.** If you leave with a balance owed, you cannot make a new booking at any Esplenin branch until it is settled.

**Our responsibility.** We are responsible for providing the room type you booked. If we cannot, because the last room was taken while you were paying or because the branch closes, we cancel the booking and refund everything you paid. **[Decide: any limit on liability for lost belongings or indirect losses]** Nothing in these terms takes away rights the law gives you.

**Governing law.** These terms follow the laws of **[country: the Philippines, or the country of the branch you booked]**. Consumer protection rules in your own country may also apply.

**Changes to these terms.** We may publish a new version. Your booking keeps the version you accepted when you booked.

**Contact.** **[Company legal name, address, email and phone]**

## privacy.collect — What we collect

**When you book:** your name, email address, phone number and country, your stay dates and number of guests, and the versions of our terms and policies you accepted. We need these to make and manage your booking.

**When you pay:** the amount, date, method and payment reference. For a bank transfer, we also keep a photo of the receipt. We never receive your card details.

**During your stay:** your room, your check-in and check-out times, any charges, and the type of ID we checked. We do not store your ID number or a copy of your ID.

**If you choose to:** your review and rating, your choice about marketing emails, and any privacy request you send.

**For security:** your IP address and a record of actions on your booking, such as cancelling it. We use these to prevent abuse and to resolve problems.

**Who sees it.** Staff of the branch you booked, and company administrators. We also use service providers: Stripe for card payments, and providers for email, hosting and file storage. They may process data in other countries. **[Confirm: "We do not sell your data."]**

**Data protection contact.** **[Name or role, and email, of the person who handles privacy questions]**

## privacy.retention — How long we keep data

| Data | How long |
| --- | --- |
| Bookings, payments and invoices | 5 years from the tax filing deadline. Then we remove your name, email and phone |
| The history of actions on your booking | As long as the booking |
| Booking details you entered but did not complete | Removed by an hourly clean-up once they are 24 hours old |
| Emails we sent you | 90 days |
| Reviews | As long as the booking. The comment is cleared when your data is anonymized |
| Your marketing choice | Permanently, as proof of your choice |
| Privacy requests | 3 years |
| Technical logs | 7 days |
| Database backups | Up to 7 days |

You can ask us to anonymize your data earlier on the Privacy requests page. We cannot do this while you have an unpaid balance.

## Notes for building it (1b)

- `/legal/[doc]` shows one paragraph per section. These texts need several paragraphs and a table.
- The retention promises are true only once the data retention job and the hourly backups run. Both must exist before a real guest uses the site.
- The text needs a version and an effective date. `legal_document_versions` rows can never be edited or deleted, so load the final text only after the owner approves it.
