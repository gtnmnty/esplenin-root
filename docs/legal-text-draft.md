# Legal Text Draft

Status: Version 1.0 of the three documents is built from this text and loaded by the dev and staging seed (2026-12-20, Step 6 B). The production rows wait for the Before production gates in the tracker. The company and contact details are made up, and no lawyer has read it.

Text for the three sections of `/legal/[doc]` that still show "To be supplied by the owner". Facts come from S02, S07, S08 and the retention table in `hotel_schema_v4.1.md`. The parts the docs did not cover were in brackets; the owner answered them on 2026-12-20.

This is a draft, not legal advice. Have a lawyer read it before any real guest uses the site.

All company names, addresses, emails and phone numbers in this text are made up for this project. The email domain is reserved (.example) and the phone number is in a range kept for fiction.

## terms.other — Other terms

**House rules.** Bring a valid ID: we check it before you check in. Check-in and check-out times are shown with your booking. Please follow the safety instructions at the hotel. Smoking, including e-cigarettes, is not allowed anywhere indoors. Pets are not allowed; service animals are welcome. Only the guests named on the booking may stay overnight. Quiet hours are 22:00 to 07:00.

**Damage.** If you or your guests damage the room or hotel property, you pay the reasonable cost of repair or replacement. We add it to your booking's bill and give you a receipt. Damage we find after you check out is charged the same way, and until it is paid it counts as an unpaid balance.

**Unpaid balances.** If you leave with a balance owed, you cannot make a new booking at any Esplenin branch until it is settled.

**Our responsibility.** We are responsible for providing the room type you booked. If we cannot, because the last room was taken while you were paying or because the branch closes, we cancel the booking and refund everything you paid. We are not responsible for valuables you leave outside the room safe or the front desk, or for indirect losses such as missed flights or lost earnings, except where the law makes us responsible. Nothing in these terms takes away rights the law gives you.

**Governing law.** These terms follow the laws of the country where the branch you booked is located, and the courts of that country decide any dispute. Consumer protection rules in your own country may also apply.

**Changes to these terms.** We may publish a new version. Your booking keeps the version you accepted when you booked.

**Contact.** Esplenin Hotels Corporation, 100 Lantern Avenue, Harbor District, Port Esplen. Email: legal@esplenin.example. Phone: +1 202-555-0143.

## privacy.collect — What we collect

**When you book:** your name, email address, phone number and country, your stay dates and number of guests, and the versions of our terms and policies you accepted. We need these to make and manage your booking.

**When you pay:** the amount, date, method and payment reference. For a bank transfer, we also keep a photo of the receipt. We never receive your card details.

**During your stay:** your room, your check-in and check-out times, any charges, and the type of ID we checked. We do not store your ID number or a copy of your ID.

**If you choose to:** your review and rating, your choice about marketing emails, and any privacy request you send.

**For security:** your IP address and a record of actions on your booking, such as cancelling it. We use these to prevent abuse and to resolve problems.

**Who sees it.** Staff of the branch you booked, and company administrators. We also use service providers: Stripe for card payments, and providers for email, hosting and file storage. They may process data in other countries. We do not sell your data.

**Data protection contact.** Our Data Protection Officer, at privacy@esplenin.example. You can also send a request on the Privacy requests page.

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
