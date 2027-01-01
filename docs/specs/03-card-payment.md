# Spec 03 — Card Payment (Phase 1c)

Status: Implemented
Scope items: 8, 11 (the email for a paid booking that could not be completed, with its refund)
Date: 2026-12-25
Written from: backend `be037d3`, frontend `2650b72`, root `3013241`, `stripe-java` 35.0.0 (API version `2026-12-16.endive`)

How to read the tags:

- **[Settled: source]**: the project documents already decide it. The source is named.
- **[Owner, decision N]**: the owner decided it on 2026-12-25. "Owner decisions" lists all 13.
- **[Proposed]**: a small choice with no rule in the documents. It was not put to the owner one by one, and it can change during the build without changing the plan.

### What we are building

A guest on `/book` chooses "Pay in full" or "Down payment" and continues to `/book/payment`. The server saves the booking details and the frozen price in a checkout intent, then creates a Stripe PaymentIntent for the amount due now. The guest types the card into Stripe's form, which runs inside Stripe's iframe, so card data never reaches this app. When Stripe reports success through a signed webhook, one transaction claims the nights, creates the `PENDING` reservation and its `payments` row, and queues the confirmation email. The confirmation page waits for that, then hands out the private manage link once, exactly as pay after checkout does today. If the last room was taken while the guest was paying, the server records a `CANCELLED` reservation, refunds the payment automatically and tells the guest. If the payment has no checkout intent, the server refunds it and writes an audit entry. The manage page then shows real payment figures, and the unpaid limit counts only reservations with nothing paid.

This is the third of five Phase 1 parts: 1a search and price, 1b booking without a card, 1c card payment, 1d cancel and pay balance, 1e booking history.

### Scope items covered

- **Scope 8**: pay online by card, the full amount or a down payment when the branch offers one.
- **Scope 11, one email only**: the email that says a paid booking could not be completed and the payment is being refunded. The cancellation email is 1d.

### Language we agreed on

- **Card option**: the payment option `FULL_PAYMENT` or `DOWN_PAYMENT`. `PAY_AFTER_CHECKOUT` is not a card option.
- **Amount due now**: the intent's `required_payment_minor`. It is the total for full payment and `round(total × down_payment_bps / 10000)` for a down payment. It is set once when the intent is saved.
- **Checkout intent** and **PaymentIntent**: two different things. The checkout intent is this app's row in `checkout_intents`. The PaymentIntent is Stripe's object (`pi_...`). One card checkout intent has at most one PaymentIntent.
- **Start payment**: the request that creates the PaymentIntent and gives the page what Stripe's form needs. It does not charge anything.
- **Processing**: the guest has paid and the webhook has not been handled yet. No reservation exists. It is a state of the payment and confirmation pages, never a stored status.
- **Room gone**: the payment succeeded and a night of the stay had no room left when the webhook ran.
- **Orphan payment**: a successful payment whose checkout intent cannot be found.
- **Net paid**: succeeded payments minus succeeded refunds of a reservation, ignoring `DISPUTED` and `CHARGED_BACK` payments.
- **Payment status**: a label calculated from the `payments` rows of a reservation. It is not stored.
- **Webhook event**: one signed message from Stripe. Its id is recorded in `processed_webhook_events` so it is handled once.

### Decisions made

#### Flow and endpoints

| Step | Endpoint | What it does | New |
| --- | --- | --- | --- |
| 1 | `POST /api/v1/checkout-intents` (with `Idempotency-Key`) | Card option: runs the checks, saves the intent with the frozen price and the amount due now. Sends no email code | Changed |
| 2 | `POST /api/v1/checkout-intents/{id}/payment` | Creates the PaymentIntent the first time, returns the same one afterwards. Returns the client secret, the publishable key, the amount due now and the currency | New |
| 3 | Browser to Stripe | The guest pays in Stripe's form. This app receives nothing | |
| 4 | `POST /api/v1/webhooks/stripe` | Checks the signature, records the event, turns the intent into a reservation, or refunds | New |
| 5 | `GET /api/v1/checkout-intents/{id}` | Returns `OPEN`, `COMPLETED` or `ROOM_UNAVAILABLE` | Changed |
| 5 | `POST /api/v1/checkout-intents/{id}/manage-link` | Hands out the manage token once | Unchanged |

- **Reservation only after payment** [Settled: invariant 6 in `context/architecture.md`; schema section 7 "Creating a reservation" rule 3]. The intent holds the details and the frozen price until Stripe reports success.
- **Only the intent id goes to Stripe** [Settled: schema table 35 `checkout_intents`]. The PaymentIntent metadata is `checkout_intent_id` and nothing else. No name, email, phone, dates, `receipt_email` or description built from guest data.
- **PaymentIntents API, not Stripe Checkout Sessions** [Settled: schema rule 3 and the columns `provider_payment_intent_id`]. Stripe's current guide promotes Checkout Sessions with Elements, but the schema is built on PaymentIntents and the `payment_intent.succeeded` event.
- **Card only** [Settled: `context/project-overview.md` lists other online methods as out of scope]. The PaymentIntent is created with `allowed_payment_method_types = ["card"]`. API version `2026-12-16.endive` no longer accepts `payment_method_types` on create.
- **A card intent sends no email code** [Settled: schema rule 5 gives the code to pay after checkout only; rule 3 has none]. The code and verify endpoints answer 404 for a card intent, so a card intent can never become a reservation without payment.
- **One hand-off path** [Settled: Spec 02 "One hand-off path"; tracker, Phase 1b decisions]. Card bookings end at the same status and claim endpoints.
- **Start payment is its own endpoint** [Owner, decision 3]. `POST /checkout-intents/{id}/payment`. Reason: the payment page can call it again after a reload and get the same PaymentIntent, so the client secret never needs to be stored in the browser or in a new column. The first call creates the PaymentIntent with a Stripe idempotency key made from the intent id and saves `provider_payment_intent_id`. Later calls read the PaymentIntent back from Stripe by that id.
- **The start-payment call re-checks availability** [Proposed]. If a night is already sold out it answers 409 `ROOM_UNAVAILABLE` and the guest is not charged. It claims nothing. Reason: it spares a charge and a refund. The claim still happens only in the webhook.
- **The webhook path is `/api/v1/webhooks/stripe`** [Settled for the prefix: tracker, "Completed"; Proposed for the rest]. It is public, exempt from CSRF, and reads the raw request body, because Stripe signs the exact bytes.

#### The webhook

- **Signature first** [Settled: invariant 7; S07 Payment security]. `Webhook.constructEvent` checks the `Stripe-Signature` header with the webhook secret and Stripe's default tolerance of 5 minutes. A bad or missing signature answers 400 and stores nothing.
- **Each event once** [Settled: schema table 28 and rule 3]. The handler inserts the event id into `processed_webhook_events` in the same transaction as its changes. If the id is already there, it answers 200 and does nothing. The unique `provider_payment_intent_id` on `payments` is the second guard.
- **Work happens inside the request, in one transaction** [Settled: schema table 28]. Stripe's guide says to answer quickly and do complex work later. The schema requires the event row and its changes to commit together. The work is a few SQL statements, so the request stays short. A failure rolls everything back and answers 500, and Stripe retries.
- **Events handled in 1c** [Owner, decision 8]. `payment_intent.succeeded`, `refund.updated`, `refund.failed`. Every other type, including `payment_intent.payment_failed`, `payment_intent.canceled` and the dispute events, is recorded and answered 200 with no other change. Reason: a failed or cancelled card payment has no reservation to attach to, and disputes are Scope 52 in Phase 3.
- **An event without `checkout_intent_id` is ignored** [Proposed]. It is recorded and answered 200. It is never refunded. Reason: a PaymentIntent this app did not create must not be touched.
- **Snapshot events, endpoint API version equal to the SDK's** [Proposed]. The Stripe webhook endpoint is created with API version `2026-12-16.endive`, the version `stripe-java` 35.0.0 pins. If the event's object cannot be read, the handler answers 500 and logs an error. It never records such an event as handled. Seen on 2026-12-25: `stripe listen` without `--latest` sent `2026-05-27.dahlia` events, and every payment event got 500.

#### Turning a paid intent into a reservation

- **The steps** [Settled: schema rule 3]. Load the intent with a row lock. Check that the event's PaymentIntent id, amount received and currency equal the intent's `provider_payment_intent_id`, `required_payment_minor` and `currency`. Claim the nights in date order. Create the `PENDING` reservation, its nights and tax lines from the frozen quote, and the `payments` row (`PAYMENT`, `CARD`, `STRIPE`, `SUCCEEDED`). Mark the intent `COMPLETED`. Queue the `BOOKING_CONFIRMED` email. The manage token is issued by the existing code in `ReservationService.createOnline`.
- **The price is the intent's, never today's** [Settled: invariant 4 and 9; schema table 35].
- **Only availability is re-checked after payment** [Owner, decision 6]. Once the guest has paid, the server does not re-check the outstanding balance or the legal versions. It does run the stay rules and the claim. If either refuses, the booking follows the room-gone path. Reason: the documents define two refund cases only, room gone and intent missing, and a paid guest must end in one of them.
- **An intent that is `OPEN` but past `expires_at` is still booked while its row exists** [Owner, decision 6]. Once the cleanup job has deleted the row, the payment is an orphan. Reason: the guest started paying inside the 24 hours, and the row still holds the frozen price.
- **A mismatch of PaymentIntent id, amount or currency is treated as an orphan payment** [Owner, decision 6]. It can only come from a bug or a foreign object.
- **Audit actor for a webhook booking is `SYSTEM`** [Settled: schema section 8 `ActorType`, "SYSTEM: a scheduled job or webhook"]. Entries: `RESERVATION_CREATED` and `PAYMENT_RECORDED`.
- **No guest IP on the marketing consent of a card booking** [Proposed]. The webhook request comes from Stripe, and `checkout_intents` has no column for the guest's IP or browser. `marketing_consents.ip_address` and `user_agent` stay empty for card bookings.

#### Room gone

- **What is saved** [Settled: schema rule 8]. A reservation with status `CANCELLED`, `cancellation_code = 'ROOM_UNAVAILABLE'` and `cancelled_at`. No inventory is claimed. The nights and tax lines are still written, because the `check_reservation_totals` trigger (V1 lines 599-634) refuses a reservation whose rows do not add up. The `payments` row is saved as `SUCCEEDED`, and a refund row for the same amount with `refund_reason = 'ROOM_UNAVAILABLE'` and status `PENDING`. The intent becomes `COMPLETED`, because the table allows `reservation_id` only on a completed intent.
- **What the guest sees** [Owner, decision 4]. The status endpoint answers `ROOM_UNAVAILABLE` for such an intent. This is a value of the API answer, not of the database column. The confirmation page then shows the "Room no longer available" state from S04 page 5 with a "Search again" button. No manage token is issued and the claim endpoint answers 409 `CHECKOUT_NOT_COMPLETED`. The email is the guest's record.
- **The page text has no amount** [Owner, decision 4]. The status endpoint keeps returning the status only. The page says the payment is being refunded in full. The email states the amount.

#### Refunds

- **A refund row is `PENDING` until Stripe confirms it** [Settled: schema "Automatic refunds" rule 4].
- **How the refund reaches Stripe** [Owner, decision 1]. The webhook transaction only saves the `PENDING` refund row. A scheduled job with ShedLock, built like the email outbox job, sends each unsent refund to Stripe with the row's id as the Stripe idempotency key and as `metadata.refund_id`, then saves `provider_refund_id`. Reason: the booking record commits even when Stripe is down, no database connection is held during a call to Stripe, and 1d's cancellation refunds reuse the same job.
- **Both the create answer and the webhook can finish a refund** [Owner, decision 9]. If Stripe's answer to the create call already says `succeeded`, the job sets the row to `SUCCEEDED` with `paid_at`. Otherwise `refund.updated` does it. The schema text names only the webhook. Reason: it is not confirmed that Stripe sends `refund.updated` for a card refund that succeeds at once.
- **Failed refund** [Settled: schema "Automatic refunds" rule 7]. `refund.failed`, or `refund.updated` with status `failed`, sets the row to `FAILED` and stores `failure_code`.
- **A refund Stripe refuses for good** [Owner, decision 13]. If Stripe rejects the create call itself, the job sets the row to `FAILED` with Stripe's error code in `failure_code`, logs an error and does not send it again. Only a refusal of the refund counts. A timeout, a connection error, a rate limit, a Stripe server error or a rejected API key leaves the row unsent for the next run [Proposed].
- **Refund events are matched by `provider_refund_id`, then by `metadata.refund_id`** [Proposed]. The second lookup covers an event that arrives before the job has saved the Stripe id.
- **Orphan payment** [Settled: schema rule 4]. No reservation and no payment row. Inside the webhook transaction the handler writes the audit entry (`ORPHAN_PAYMENT_REFUNDED`, `entity_type = 'CHECKOUT_INTENT'`, `entity_id` = the intent id from the metadata, the Stripe id in `after_data`) and calls Stripe's refund with an idempotency key made from the PaymentIntent id. If the call fails, nothing commits, the answer is 500 and Stripe's retry repeats it. There is no table to queue it in, so this one refund is sent inside the request.
- **Staff feed notifications** [Owner, decision 5]. The schema says to notify staff for an orphan refund (`PAYMENT_ORPHAN_REFUNDED`) and a failed refund (`REFUND_FAILED`). No code writes `notifications` rows yet and no page shows them until Phase 2. 1c writes an error-level log line and the audit entry, and Phase 2 adds the feed rows at these two points. This is a temporary exception to the schema wording. Until then someone must check the logs for failed refunds.

#### Payment status and the unpaid limit

- **Net paid** [Settled: schema "Automatic refunds" rule 2].
- **The five labels** [Settled: schema section 8 "Calculated, not stored"]: `UNPAID`, `PARTIALLY_PAID`, `PAID`, `PARTIALLY_REFUNDED`, `REFUNDED`.
- **The formula** [Owner, decision 7]. No document defines it. With P = succeeded payments and R = succeeded refunds, both without disputed rows: P = 0 gives `UNPAID`. R = 0 and P less than the total gives `PARTIALLY_PAID`. R = 0 and P at least the total gives `PAID`. R above 0 and P − R = 0 gives `REFUNDED` (`UNPAID` while the booking still owes money, Spec 13 AC-17). R above 0 and P − R above 0 gives `PARTIALLY_REFUNDED`.
- **Unpaid limit** [Settled: schema "Creating a reservation" rule 5; tracker, Open Questions]. It counts `PENDING` and `APPROVED` reservations with net paid 0. It applies to pay after checkout only. A card booking is never refused by it.
- **Outstanding balance** [Settled: schema rule 2]. An email with an open outstanding balance cannot create any intent, card or not.

#### Error codes

| Code | Status | When | New |
| --- | --- | --- | --- |
| `PAYMENT_OPTION_NOT_OFFERED` | 409 | Down payment at a branch with `down_payment_bps` 0 | No |
| `ROOM_UNAVAILABLE` | 409 | A night is sold out at step 1 or at start payment | No |
| `OUTSTANDING_BALANCE` | 409 | The email has an open balance | No |
| `PAYMENT_UNAVAILABLE` | 503 | Stripe refused, failed or timed out at start payment | Yes |
| `CHECKOUT_ALREADY_COMPLETED` | 409 | Start payment on a completed intent | Yes |
| `NOT_FOUND` | 404 | Start payment on an unknown, expired or pay-after-checkout intent; code or verify on a card intent | No |
| `CHECKOUT_NOT_COMPLETED` | 409 | Claim on an open or room-gone intent | No |
| `TOO_MANY_REQUESTS` | 429 | Too many start-payment calls from one IP | No |
| `BAD_REQUEST` | 400 | Webhook with a bad or missing signature | No |

#### Configuration and secrets

- **Three settings under `app.stripe`** [Owner, decision 10]: `secret-key` and `webhook-secret` are already declared in `application.yaml` (lines 117-119) but bound nowhere. `publishable-key` is new. the backend returns the publishable key with the client secret, so one place holds all three keys and the frontend needs no build-time variable. All three are bound in `AppProperties` with the same "refuse an unset `${VAR}`" check the other secrets use, so the app does not start without them.
- **The owner adds the keys.** This plan never opens or edits a `.env` file. Before Part 1 can run, the owner adds `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` and `STRIPE_PUBLISHABLE_KEY` with Stripe test-mode values. Locally the webhook secret is the one `stripe listen` prints.
- **Test mode only** [Settled: S04 page 5 "Stripe card form test mode"; S12]. No live key is used in 1c.
- **Stripe client** [Proposed]: one `StripeClient` bean, with connect and read timeouts and the retry count read from `app.stripe` settings. No Resilience4j circuit breaker in 1c.

#### Frontend

- **Stripe's form** [Owner, decision 11]. The Payment Element limited to cards, with Apple Pay and Google Pay switched off, loaded through the `@stripe/stripe-js` package. That is one new dependency. `@stripe/react-stripe-js` is not added, because mounting one element takes a few lines.
- **Page content policy (CSP)** [Owner, decision 2]. The tracker (Open Questions L-1 and the Phase 1 decisions) says 1c must design it because Stripe has to be allowed. One policy for every page, set in `next.config.ts`, without nonces. It allows scripts from this site, `https://js.stripe.com` and `https://*.js.stripe.com` (Stripe's guide lists both), frames from Stripe's three hosts, and connections to this site and `https://api.stripe.com`. Reason: a nonce policy needs every page rendered per request, and Next's own guide says nonces do not work with partial prerendering, which `cacheComponents: true` turns on. The cost is that inline scripts stay allowed.
- **The payment page finds its intent from the URL** [Owner, decision 3]: `/book/payment?…stay…&checkout=<id>`. The stay values in the URL feed the summary, as on `/book`. The amount due now comes from the server's answer, never from a calculation in the browser.
- **3-D Secure stays on the page** [Proposed]. The page calls `confirmPayment` with `redirect: "if_required"` and a `return_url` of the confirmation page. For cards Stripe shows the challenge in a dialog and the page continues when it ends.
- **No countdown timer** [Settled: S04 page 5].
- **Polling** [Owner, decision 12]. Every 2 seconds, for 60 seconds, then a "still waiting" message.

#### Build split

Five parts, each one branch. Backend first, and the frontend part that lets a guest reach card payment is last, so no guest can pay before the refund paths exist. See "How to build it".

### Where every value comes from

| Value the feature needs | Source | Status |
| --- | --- | --- |
| Which options a branch offers | `system_settings.down_payment_bps` and `allow_pay_after_checkout`, through `BranchService`. Full payment is always offered | Decided (schema "Down payments" rule 1) |
| Down payment percentage | `system_settings.down_payment_bps`, 0 or 3000 to 10000 (CHECK, V1 line 1100) | Decided |
| Amount due now | `PriceCalculator.share`, half up; frozen in `checkout_intents.required_payment_minor` | Decided (schema "Down payments" rule 2) |
| Total, tax, nightly rates | `checkout_intents.quote` and its totals | Decided |
| Currency | `checkout_intents.currency`, copied from the branch | Decided |
| Amount sent to Stripe | `required_payment_minor` unchanged. The demo data stores JPY in whole yen and PHP in centavos, which is Stripe's smallest unit for both. `frontend/components/shared/money.ts` reads amounts the same way | Decided |
| PaymentIntent id | Stripe's answer, saved in `checkout_intents.provider_payment_intent_id`, copied to `payments.provider_payment_intent_id` | Decided |
| Client secret | Stripe's answer, returned to the page, never stored or logged | Decided (decision 3) |
| Publishable key | `app.stripe.publishable-key` | Decided (decision 10) |
| Secret key, webhook secret | `app.stripe.secret-key`, `app.stripe.webhook-secret` (environment) | Decided |
| Webhook signature tolerance | Stripe's default, 5 minutes | Proposed |
| Checkout intent id in the webhook | `metadata.checkout_intent_id` of the PaymentIntent | Decided |
| Amount the guest paid | The PaymentIntent's received amount, checked against `required_payment_minor` | Decided |
| `payments.paid_at` | The time the webhook is handled, from the injected `Clock` | Proposed |
| Refund amount for room gone | The payment's `amount_minor` | Decided (schema "Automatic refunds" rule 2) |
| Refund amount for an orphan | The PaymentIntent's received amount, from the event | Decided |
| Refund id | Stripe's answer, saved in `payments.provider_refund_id` | Decided |
| Refund failure reason | Stripe's `failure_reason`, saved in `payments.failure_code` | Proposed |
| Net paid, payment status | Calculated from `payments` rows | Decided (decision 7) |
| Paid and balance on the manage page | Net paid; total minus net paid | Decided |
| Checkout status for the confirmation page | `checkout_intents.status`, plus the reservation's status and cancellation code | Decided (decision 4) |
| Reservation number | The existing generator in `CheckoutIntentService` | Decided |
| Room-gone email: name, number, amount, locale | The intent's guest fields and the payment row | Decided (decision 9) |
| Who receives staff notifications | Nobody in 1c. Phase 2 needs a rule: none exists in S02, S03, S04 or the schema | Decided (decision 5) |
| Polling interval and time limit | 2 seconds, 60 seconds | Decided (decision 12) |
| Refund job interval | 30 seconds, like the email outbox | Decided (decision 12) |
| Stripe timeouts and retries | 5 seconds connect, 15 seconds read, 2 retries | Decided (decision 12) |
| Start-payment rate limit | 10 per IP in 15 minutes, like `app.booking.intents-per-ip` | Decided (decision 12) |
| Intent lifetime | `app.booking.intent-ttl`, 24 hours | Decided |
| Stripe hosts in the policy | Stripe's security guide | Decided, see "Could not verify" |

### Acceptance criteria

Every endpoint below is public. "Public" means: no session is needed, and a signed-in Receptionist, Supervisor, Manager or Super Admin gets the same answer as a guest.

#### Part 1 — Card options and start payment (backend)

- AC-1: `POST /checkout-intents` with `FULL_PAYMENT` and an otherwise valid request answers 201. The saved intent has `payment_option = FULL_PAYMENT`, `required_payment_minor` equal to `total_minor` and no `provider_payment_intent_id`. No email code row is created and no email is queued.
- AC-2: With `DOWN_PAYMENT` at a branch whose `down_payment_bps` is 3000, `required_payment_minor` is the total times 0.3, rounded half up. A total of 2072005 gives 621602.
- AC-3: `DOWN_PAYMENT` at a branch whose `down_payment_bps` is 0 answers 409 `PAYMENT_OPTION_NOT_OFFERED` and saves nothing. `FULL_PAYMENT` is accepted at every active branch, including one with pay after checkout off.
- AC-4: The checks keep the Spec 02 order: input, stay rules, availability, payment option, outstanding balance, unpaid limit, legal versions. For a card option the unpaid limit is skipped: an email with two active unpaid reservations gets 201. An email with an open outstanding balance gets 409 `OUTSTANDING_BALANCE`.
- AC-5: A repeated card request with the same `Idempotency-Key` and email returns the first intent unchanged, even if other fields differ. The same key with another email answers 409 `IDEMPOTENCY_KEY_REUSED`. This is the rule of Spec 02 AC-15 and the schema.
- AC-6: `POST /checkout-intents/{id}/payment` on an open card intent answers 200 with the client secret, the publishable key, the amount due now and the currency. Stripe received one PaymentIntent whose amount is `required_payment_minor`, whose currency is the intent's, that accepts cards only, and whose metadata is exactly `checkout_intent_id`. The intent row now holds the PaymentIntent id.
- AC-7: A second call, and two calls at the same moment, return the same PaymentIntent. Stripe holds exactly one PaymentIntent for the intent.
- AC-8: The call answers 404 with the same body for an unknown id, an expired intent and a pay-after-checkout intent. It answers 409 `CHECKOUT_ALREADY_COMPLETED` for a completed intent.
- AC-9: If a night of the stay has sold out since step 1, the call answers 409 `ROOM_UNAVAILABLE` and creates no PaymentIntent.
- AC-10: If Stripe fails or does not answer within the timeout, the call answers 503 `PAYMENT_UNAVAILABLE` and the intent is unchanged. At that moment a pay-after-checkout booking still completes.
- AC-11: `POST /checkout-intents/{id}/code` and `/verify` on a card intent answer 404. No code is issued and no reservation is created.
- AC-12: More start-payment calls from one IP than the limit in the window answer 429 with `Retry-After`.
- AC-13: Start payment without the CSRF token answers 403 `CSRF_INVALID`.
- AC-14: The app refuses to start when any of the three Stripe settings is unset. The log of a full card booking contains no client secret, secret key, webhook secret or `Stripe-Signature` value.

#### Part 2 — Webhook and the paid reservation (backend)

- AC-15: `POST /webhooks/stripe` needs no session and no CSRF token. With a valid signature it answers 200. With a missing or wrong signature, or a timestamp older than the tolerance, it answers 400, and no row is added to any table.
- AC-16: A `payment_intent.succeeded` event for an open card intent, with a matching PaymentIntent id, amount and currency, produces in one transaction: a `PENDING` reservation with the intent's price, payment option and `required_payment_minor`; its nights and tax lines; one claimed room on each night; one `payments` row (`PAYMENT`, `CARD`, `STRIPE`, `SUCCEEDED`, the amount due now, the PaymentIntent id, `paid_at`); the intent `COMPLETED` with its `reservation_id`; one queued `BOOKING_CONFIRMED` email; audit entries `RESERVATION_CREATED` and `PAYMENT_RECORDED` with actor `SYSTEM`; and the event row with `processed_at`.
- AC-17: The same event delivered twice, one after the other or at the same moment, produces one reservation, one payment row and one email. Both deliveries answer 200.
- AC-18: A second event with a new id for an already completed PaymentIntent answers 200 and changes nothing.
- AC-19: If any step fails, nothing commits, the event row included, and the answer is 500. A later delivery of the same event then succeeds.
- AC-20: `payment_intent.payment_failed`, `payment_intent.canceled` and every unhandled event type answer 200, are recorded, and create no reservation, payment or email. An intent that is never paid stays `OPEN` until the cleanup job deletes it.
- AC-21: A `payment_intent.succeeded` event without `checkout_intent_id` in its metadata is recorded, answers 200, and causes no refund.
- AC-22: After AC-16, `GET /checkout-intents/{id}` answers `COMPLETED`, the first `POST …/manage-link` returns a token, and the second answers 409 `LINK_ALREADY_CLAIMED`.
- AC-23: `GET /manage/booking` answers `PAID`, paid equal to the total and balance 0 for a full payment; `PARTIALLY_PAID`, paid equal to the down payment and balance equal to the rest for a down payment; `UNPAID`, paid 0 and balance equal to the total for pay after checkout.
- AC-24: An email with two active card-paid reservations, one of them a down payment, can create a pay-after-checkout intent. An email with two active pay-after-checkout reservations still gets 409 `UNPAID_LIMIT_REACHED`.
- AC-25: The stored event payload and every table column contain no card number, expiry date or security code, and no request this API receives carries one.
- AC-26: With Redis stopped, AC-16 still passes.

#### Part 3 — Room gone, refunds and orphan payments (backend)

- AC-27: A `payment_intent.succeeded` event for an intent with a sold-out night produces in one transaction: a reservation with status `CANCELLED`, `cancellation_code = ROOM_UNAVAILABLE` and `cancelled_at`, with its nights and tax lines; no change to any `booked_rooms`; the `SUCCEEDED` payment row; a refund row (`REFUND`, `PENDING`, the same amount, `refund_reason = ROOM_UNAVAILABLE`, linked to the payment); the intent `COMPLETED`; one queued room-gone email; audit entries `RESERVATION_CREATED`, `RESERVATION_CANCELLED`, `PAYMENT_RECORDED` and `REFUND_ISSUED`. No manage token is issued and no `BOOKING_CONFIRMED` email is queued.
- AC-28: Fifty intents for the last room of a type, with their fifty success events handled at once, give exactly one `PENDING` reservation and forty-nine `CANCELLED` ones, each with a refund row. `booked_rooms` never passes `total_rooms`.
- AC-29: Within one job interval the refund job sends each unsent `PENDING` Stripe refund once, with the PaymentIntent id, the amount, and the row id as idempotency key and as `metadata.refund_id`, and saves `provider_refund_id`. While Stripe is unavailable the row stays unsent and the next run tries again. Two app instances never send the same refund twice.
- AC-30: A refund that Stripe reports as succeeded, in the create answer or in `refund.updated`, becomes `SUCCEEDED` with `paid_at`. A repeated event changes nothing.
- AC-31: `refund.failed`, or `refund.updated` with status `failed`, sets the row to `FAILED` with `failure_code`, and an error is logged with the refund row id. The same happens when Stripe refuses the create call for good, and the job does not send that refund again. A timeout, a rate limit, a Stripe server error or a rejected API key leaves the row `PENDING` and unsent.
- AC-32: A refund event that arrives before `provider_refund_id` is saved is matched through `metadata.refund_id`. A refund event that matches no row is recorded and answers 200.
- AC-33: A `payment_intent.succeeded` event whose intent id matches no row, or whose PaymentIntent id, amount or currency differs from the intent's, asks Stripe once for a refund of the full amount received, creates no reservation and no payment row, and writes one audit entry `ORPHAN_PAYMENT_REFUNDED` with `entity_type = CHECKOUT_INTENT`, the intent id, and the PaymentIntent id in `after_data`. It answers 200.
- AC-34: If Stripe's refund call fails in AC-33, the answer is 500 and nothing commits. The next delivery repeats the call with the same idempotency key, and Stripe refunds once.
- AC-35: For a room-gone intent, `GET /checkout-intents/{id}` answers `ROOM_UNAVAILABLE` and `POST …/manage-link` answers 409 `CHECKOUT_NOT_COMPLETED`.
- AC-36: A room-gone reservation does not count toward the unpaid limit. After its refund succeeds its payment status is `REFUNDED`.

#### Part 4 — Confirmation page and manage page (frontend)

- AC-37: The confirmation page asks for the status every 2 seconds. While the answer is `OPEN` it shows "Confirming your booking..." and announces it to screen readers. On `COMPLETED` it claims the link once and opens `/manage#token=<token>`. A pay-after-checkout booking still ends on the manage page with no visible wait.
- AC-38: On `ROOM_UNAVAILABLE` the page shows the "Room no longer available" state with a "Search again" button, and sends no claim request.
- AC-39: If the answer is still `OPEN` after 60 seconds, the page stops asking and shows a "still waiting" message that says an email will follow if the payment went through. A retry button starts the wait again.
- AC-40: A 404, a 429 and a server error show the states the page already has for them.
- AC-41: The manage page shows the payment status chip, the amount paid and the balance from the API for `UNPAID`, `PARTIALLY_PAID` and `PAID`, and accepts all five status values without an error.
- AC-42: Every new text exists in each locale folder under `frontend/messages/`, and no color is hard-coded.

#### Part 5 — Page policy, `/book` and `/book/payment` (frontend)

- AC-43: Every page answer carries the content policy header. On `/book/payment` Stripe's script and frame load with no policy error in the console. A script tag pointing at any other host is blocked.
- AC-44: `/book` offers "Pay in full" at every branch, "Down payment" with its amount when the quote has one, and "Pay after checkout" when the branch allows it. With the demo data Manila shows three options and Kyoto shows "Pay in full" only. No option shows "not available yet".
- AC-45: With a card option chosen, the submit button reads "Continue to Payment", the request carries that option, and a 201 opens `/book/payment` with the stay values and the checkout id. No code dialog opens. Pay after checkout behaves as before.
- AC-46: `/book/payment` shows the amount due now from the server's answer and the stay summary, and mounts Stripe's card form. The page has no card input of its own, and no request to `/api/**` contains card data.
- AC-47: Paying with Stripe's test card 4242 4242 4242 4242 disables the pay button, shows the Processing state, then opens the confirmation page and ends on the manage page with `PAID` or `PARTIALLY_PAID`.
- AC-48: A declined test card shows the Failed state with Stripe's message and a way to try again. No reservation exists. A second attempt with a good card on the same page succeeds, and Stripe shows one PaymentIntent.
- AC-49: A test card that requires 3-D Secure shows the challenge on the page and then continues as AC-47.
- AC-50: The page shows a state for each refusal of start payment: 404 gives "this checkout is no longer valid" with a link to search; `CHECKOUT_ALREADY_COMPLETED` opens the confirmation page; `ROOM_UNAVAILABLE` gives the room-gone state with text that says nothing was charged; `PAYMENT_UNAVAILABLE` gives "card payment is unavailable right now" with a retry button; 429 gives the existing too-many-requests state.
- AC-51: Reloading `/book/payment` shows the form again for the same PaymentIntent. `?preview=` and `?pay=` no longer change the page.
- AC-52: The page has no countdown timer, is marked `noindex`, and shows Stripe's form in the page's language.
- AC-53: `./mvnw verify`, `pnpm build` and `pnpm lint` pass.

### Assumptions

- Each environment has its own Stripe test account and keys (S12), so a PaymentIntent without this app's metadata is rare.
- Stripe's minimum charge (about 0.50 USD in the charge currency) is far below any amount due now. If Stripe refuses an amount, the guest sees `PAYMENT_UNAVAILABLE`.
- The confirmation email for a card booking is the existing `BOOKING_CONFIRMED` template with the same three values. It does not state the amount paid.
- The room-gone email uses a new template key `BOOKING_ROOM_UNAVAILABLE` with the guest's name, the reservation number and the refunded amount, and no link.
- `REFUND_ISSUED` is written when the refund row is created, not when Stripe confirms it.
- A room-gone booking writes no marketing consent, because no booking was made.
- Stripe sends no receipt email, because `receipt_email` is never set.
- Email texts follow the practice of the existing templates (`resources/i18n/email.properties`).
- The 50-guest test runs against Testcontainers with a stubbed Stripe gateway. The k6 run on staging waits for staging (Phase 0 Part 5, deferred).
- Card payment is exercised by hand with the Stripe CLI (`stripe listen --latest --forward-to localhost:8081/api/v1/webhooks/stripe`; without `--latest` the app cannot read the events). The Playwright card flow is run by hand and skips without Stripe keys.
- Spec 02 changes when Part 3 merges: its status endpoint line and AC-32 gain the third value. Until then they describe the running code.

### Owner decisions

The owner accepted recommendations 1 to 12 and the terms above on 2026-12-25, and added decision 13 the same day.

| # | Decision | Chosen | Not chosen |
| --- | --- | --- | --- |
| 1 | How a refund reaches Stripe | The webhook transaction saves a `PENDING` row and a scheduled job sends it. An orphan refund is sent inside the request, because the schema gives it no row | Calling Stripe inside the webhook transaction |
| 2 | Page content policy | One policy without nonces for all pages, with Stripe's hosts and `'unsafe-inline'` scripts. Before production, review nonces for the payment route | Nonces now; Next's experimental hashes |
| 3 | Start payment | A separate `POST /checkout-intents/{id}/payment`, called on every page load, with the checkout id in the URL | Creating the PaymentIntent inside `POST /checkout-intents` |
| 4 | What a room-gone guest sees | A third status value `ROOM_UNAVAILABLE`, no manage link, page text without the amount. Changes Spec 02 AC-32 | The manage page with the cancelled booking |
| 5 | Staff feed notices for orphan and failed refunds | Log and audit in 1c, feed rows in Phase 2 | Building the writer now |
| 6 | A paid booking that cannot be made for another reason | A stay-rule refusal follows the room-gone path. An expired intent whose row exists is booked. A mismatch of id, amount or currency is an orphan | Cancelling the PaymentIntent when the intent expires |
| 7 | Payment status | The formula under "Payment status and the unpaid limit". `PARTIALLY_REFUNDED` uses the grey chip, like Refunded | |
| 8 | Webhook events | `payment_intent.succeeded`, `refund.updated`, `refund.failed`. Dispute events are not registered until Phase 3 | |
| 9 | Emails and refund completion | One room-gone email that states the refund, none when the refund succeeds. Stripe's create answer or the webhook can complete a refund | |
| 10 | Keys | The backend serves the publishable key. All three keys are required at startup. The owner adds test-mode keys to the environment files before Part 1 | |
| 11 | Stripe's form | Payment Element, cards only, wallets off. Adds `@stripe/stripe-js`, which changes `pnpm-lock.yaml` | `@stripe/react-stripe-js` |
| 12 | Numbers with no S08 value | Polling every 2 seconds for 60 seconds; refund job every 30 seconds; Stripe 5 seconds connect, 15 seconds read, 2 retries; start payment 10 per IP in 15 minutes. All are settings; add them to S08 at the next docs sync | |
| 13 | A refund Stripe refuses for good | The row becomes `FAILED` with `failure_code`, an error is logged, and the job stops sending it | Sending it again on every run |

### Open decisions

None.

### Not in 1c

- Cancelling a booking, the refund on cancellation, the cancellation email and paying a balance online: 1d (Scope 14, 15).
- Booking history: 1e (Scope 13).
- Disputes and chargebacks, `payment_disputes` rows and the `DISPUTE_OPENED` notice: Phase 3 (Scope 52).
- Payments recorded by staff, the "Refunds to Record" list and `REFUND_TO_RECORD`: Phase 2 (Scope 28).
- Goodwill refunds and approvals.
- The no-show and expired-Pending job and its refunds.
- Receipt and invoice PDF, including the "Download receipt" button of S04 page 6 (Scope 16).
- The staff notifications panel and every `notifications` row (decision 5).
- The `NEW_BOOKING` staff notice, which 1b does not write either.
- Other online payment methods, wallets, Link and saved cards.
- Live Stripe keys, staging and the k6 load run.
- The 30-day clearing of `processed_webhook_events.payload` and other retention jobs.
- The Before production items: real client IP, Sentry token scrubbing, database log parameters.
- Any change to `hotel_schema_v4.1.md` or a new migration. 1c needs none.

### How to build it

Each part is one branch with the same name in the repo it touches. Merge in this order.

#### Part 1 — Card options and start payment (backend, `feature/1c-part-1-start-payment`)

1. `config/AppProperties.java`: add a `Stripe` record (secret key, webhook secret, publishable key, timeouts, retries). `application.yaml`: add `publishable-key` and the timeout settings beside lines 117-119. Give the test configuration dummy values. Update `AppPropertiesTests`.
2. `payments/StripeGateway.java` (interface: create PaymentIntent, read PaymentIntent, refund) and `payments/StripeClientGateway.java` (the `StripeClient` implementation). Tests replace the interface with `@MockitoBean`, as `CheckoutVerifyTests` does for other beans.
3. `availability/dto/BookingQuote.java`: add the down payment amount that `PriceCalculator.Price` already calculates, so the rounding rule has one home.
4. `reservations/CheckoutIntentService.java`: in `requireGuestRules` (lines 272-287) accept `FULL_PAYMENT` always and `DOWN_PAYMENT` when the branch offers it, and apply the unpaid limit to pay after checkout only. In `create` (lines 127 and 132) save the chosen option and its amount due now, and issue a code only for pay after checkout. Make the code and verify methods answer 404 for a card intent. Add `startPayment(id, ip)`.
5. `reservations/CheckoutIntentController.java`: `POST /{id}/payment`. `reservations/dto/`: `StartPaymentResponse`. `reservations/CheckoutIntentRateLimiter.java`: the new limit.
6. `security/SecurityConfig.java`: add `/api/v1/checkout-intents/*/payment` to the public POST list. `exceptions/ErrorCode.java`: `PAYMENT_UNAVAILABLE`, `CHECKOUT_ALREADY_COMPLETED`.
7. Tests: AC-1 to AC-14 in a new `CardCheckoutIntentTests`. Closes TC-008-04, TC-008-05, TC-008-14.

#### Part 2 — Webhook and the paid reservation (backend, `feature/1c-part-2-webhook`)

1. `payments/repositories/`: `PaymentRepository`, `ProcessedWebhookEventRepository` (an insert that does nothing on a repeated id and reports which happened).
2. `payments/PaymentService.java`: record a card payment for a reservation; net paid and payment status for one or several reservations.
3. `payments/StripeWebhookController.java` (`POST /api/v1/webhooks/stripe`, raw body) and `payments/StripeWebhookService.java` (signature, event row, dispatch by type).
4. `security/SecurityConfig.java`: make the webhook path public and exempt it, and only it, from CSRF (line 71).
5. `reservations/CheckoutIntentService.java`: `completePaid(...)`, sharing the claim, the number retry and the completion with `book`. `reservations/ReservationService.createOnline`: take the audit actor, and accept an empty IP and user agent.
6. `reservations/mapper/ManageBookingMapper.java` (lines 16-19) and `ManageBookingService.java`: real payment status, paid and balance. `reservations/repositories/ReservationRepository.java` and `requireGuestRules`: count only reservations with net paid 0.
7. Tests: AC-15 to AC-26 in a new `StripeWebhookTests`, with payloads signed by the test webhook secret. Closes TC-008-01, -02, -07, -08, -10, -13.

#### Part 3 — Room gone, refunds and orphan payments (backend, `feature/1c-part-3-refunds`)

1. `reservations/ReservationService.java`: create the `CANCELLED` room-gone reservation. `CheckoutIntentService.completePaid`: catch the refused claim and take that path. `status(id)` and `dto/CheckoutStatusResponse.java`: the third value, through an API enum separate from `CheckoutIntentStatus`.
2. `payments/PaymentService.java`: create an automatic refund row (`Payment.refundOf`). `payments/RefundJob.java`: the ShedLock job that sends unsent refunds. `StripeWebhookService`: `refund.updated` and `refund.failed`.
3. Orphan path in `StripeWebhookService`. `audit/AuditService.java`: a way to write `after_data`, which no method offers today.
4. `notifications/EmailOutboxService.java`: a method that queues a guest email with no link. `notifications/EmailTemplate.java`, `templates/email/booking-room-unavailable.html`, `i18n/email.properties`: the room-gone email.
5. Tests: AC-27 to AC-36 in `StripeWebhookTests`, a new `RefundJobTests` and a new `CardBookingConcurrencyTests`. Closes TC-008-09, -11, -12. `EnumCheckConstraintTests` already covers the enums.

#### Part 4 — Confirmation page and manage page (frontend, `feature/1c-part-4-confirmed-page`)

1. Read the Next 16 guides in `frontend/node_modules/next/dist/docs/` first, as `frontend/AGENTS.md` says.
2. `features/booking/checkout-api.ts`: a status call. `features/booking/claim-view.tsx`: wait for the status, then claim; the room-gone and still-waiting states.
3. `features/booking/manage-api.ts` (line 15): the five status values. `features/booking/manage-view.tsx` and the status chip: labels and colors.
4. `messages/*/booking.json`: the new texts.
5. `e2e/manage-pages.spec.ts` and a mocked confirmation-page test: AC-37 to AC-42.

#### Part 5 — Page policy, `/book` and `/book/payment` (frontend, `feature/1c-part-5-payment-page`)

1. `next.config.ts`: the content policy from decision 2, with `'unsafe-eval'` in development only, as Next's guide requires.
2. `package.json`: add `@stripe/stripe-js`.
3. `features/booking/stay.ts` and `book-form.tsx`: offer the options the quote and the branch allow, send the chosen option, and route a card option to `/book/payment`. `checkout-api.ts`: the start-payment call and its refusals.
4. `app/book/payment/page.tsx`: remove the placeholder and the `?preview=` and `?pay=` switches. New `features/booking/payment-form.tsx`: the client component that starts payment, mounts Stripe's element, confirms, and shows each state.
5. `messages/*/booking.json`: update `book.soon`, `noPayAfter` (line 646) and the `payment.*` and `taken.*` texts (line 702).
6. `e2e/booking-pages.spec.ts`: replace the preview tests. New `e2e/card-booking-flow.spec.ts`, run by hand with the backend, Mailpit and `stripe listen --latest`: AC-43 to AC-52.

#### After the last part

Run `/check verify` and `/check review`, then `/docs-sync` for `context/test-cases.md`, the tracker, `CLAUDE.md` (the Stripe CLI command) and Spec 02 AC-32. Because 1c touches money, the architect skill suggests a second read of this spec by a fresh session before the build starts.

### Conflicts found between the documents, the schema and the code

1. **Checkout status values.** `docs/specs/02-booking-without-card/index.md` line 41 and its AC-32 say the status endpoint returns only `OPEN` or `COMPLETED`. S04 page 6 says the confirmation page shows "Room no longer available". Schema rule 8 (`hotel_schema_v4.1.md` line 1676) makes a room-gone intent `COMPLETED`. The page cannot tell the two apart without a third value.
2. **Payment status lists.** Schema section 8 (lines 2115-2116) has five labels including `PARTIALLY_REFUNDED`. `frontend/features/booking/manage-api.ts` line 15 accepts `UNPAID, PARTIALLY_PAID, PAID, REFUNDED, OUTSTANDING` and would reject `PARTIALLY_REFUNDED`. `context/ui-context.md` lines 54-60 lists Outstanding and no Partially refunded. S08 adds Processing.
3. **Hand-off wording.** Schema rule 10 (line 1678) says the server issues the token when polling sees `COMPLETED` and a second request gets "check your email". The code uses a separate `POST …/manage-link` and 409 `LINK_ALREADY_CLAIMED`. Spec 02 approved this; the schema text was not updated.
4. **Stripe settings.** `hotel-reservation/src/main/resources/application.yaml` lines 117-119 declare `app.stripe.secret-key` and `webhook-secret`. `config/AppProperties.java` binds neither, and no publishable key setting exists.
5. **Audit data.** Schema rule 4 (line 1664) needs the Stripe id in `after_data`. Every method in `audit/AuditService.java` (from line 27) writes an empty `after_data`.
6. **Guest email without a link.** Schema rule 8 needs an email with no secret link. `notifications/EmailOutboxService.java` only has `queueSecretLink` and `queueGuestSecret`.
7. **Staff notifications.** Schema rules 4 and 7 (lines 1664 and 1692) say to notify staff. `notifications/` has no code that writes a `notifications` row, and no document says which employees receive one.
8. **Refund completion.** Schema "Automatic refunds" rule 4 (line 1689) says the webhook sets a Stripe refund to `SUCCEEDED`. Stripe's API can answer the create call with `succeeded` already.
9. **Answer quickly or one transaction.** Stripe's webhook guide says to return 2xx before complex logic. Schema table 28 requires the event row and its changes in one transaction. This spec follows the schema.
10. **Webhook events to register.** The schema setup list (line 1892) includes `payment_intent.payment_failed`, `payment_intent.canceled` and the dispute events. No document says what the first two do when no reservation exists, and disputes are Phase 3 in S14.
11. **Card booking and the guest's IP.** `ReservationService.createOnline` (line 73) passes the guest's IP and browser to the marketing consent. A webhook request carries Stripe's, and `checkout_intents` has no column to keep the guest's.
12. **Down payment in the frozen quote.** `availability/PriceCalculator.java` line 38 calculates the down payment, but `availability/dto/BookingQuote.java` does not carry it, and `CheckoutIntentService.java` line 132 saves 0.
13. **Card options refused in code.** `reservations/CheckoutIntentService.java` lines 272-287 refuse every option except pay after checkout, and line 127 saves `PAY_AFTER_CHECKOUT` whatever was sent. Expected until 1c; listed so the build removes both.
14. **Page texts.** `frontend/messages/en/booking.json` line 702 says "No reservation was made" for room gone, while the schema saves a `CANCELLED` reservation. Line 646 says card payment is not available yet.
15. **Known items, unchanged by 1c.** S10 says intent cleanup runs once a day and the code runs hourly. S04 pages 6 and 7 say `/manage/[token]` and the app uses `/manage#token=`. Tracker, Open Questions, "Design pages": unknown ids on `/book/payment` answer 200 in a production build.

### Notes from the build of Parts 3 to 5 (2026-12-25)

Choices the spec leaves open. None changes an acceptance criterion.

- A room-gone or refused stay rolls its transaction back first, then the cancelled booking, payment and refund are saved in a second transaction. The event row and the lock are checked again in it.
- An orphan refund that Stripe refuses as "already refunded" counts as done. Any other refusal answers 500, so Stripe sends the event again.
- A run of the refund job starts no new Stripe call after one minute. This is a technical guard, not a business setting.
- `/book` preselects "Pay in full". Sending the form again after coming back from the payment page makes a new checkout, because the old one may be paid or blocked at Stripe.
- `/book/payment` does not check rooms left itself: start payment does. A guest who reloads after paying for the last room would otherwise read "sold out".
- A reload after a payment that went through opens the confirmation page.
- The stay summary on `/book/payment` shows today's quote. The amount due is the frozen one from the server.

Added by the review fixes (`docs/reviews/2026-12-25-phase-1c-card-payment.md`):

- Stripe removes an idempotency key after 24 hours. So the refund job first looks at Stripe for the refund of a row that is 23 hours old or older, by `metadata.refund_id`, and sends it only when there is none.
- The cleanup deletes a completed intent only by its completion time, as schema section 6 says. A guest who pays late keeps the confirmation page for an hour.
- A start payment call that gets no answer in the page's 30 seconds shows the `PAYMENT_UNAVAILABLE` state. The backend can wait about 47 seconds for a Stripe that hangs, with the numbers of decision 12.
- A stay rule refusal of start payment shows the "no longer valid" state.

### Could not verify

Check each point before the part that uses it.

- No test, build or app run was made for this spec. Every statement about the code comes from reading it.
- The `.env` files were not opened, so it is unknown whether the Stripe variables already exist there.
- Stripe's changelog says `allowed_payment_method_types` lists the types to accept (read during the Part 1 build). It does not say outright that `["card"]` keeps out Link and wallets. Settled on 2026-12-25 with test keys: the PaymentIntent's `payment_method_types` is `card` only.
- Settled on 2026-12-25: Stripe sends `refund.updated` also for a card refund that succeeds at once.
- Settled in Part 2: `Webhook.constructEvent` accepts an injected clock, and an event of another API version cannot be read, so it answers 500. Settled on 2026-12-25: events arrive in the version of the endpoint or listener, so a real endpoint must be created with `2026-12-16.endive`.
- The Payment Element's behavior with `allowed_payment_method_types = ["card"]`: whether Link or wallets still appear, and the exact options to switch them off. Stripe's "accept a payment" page returned only an index, so its Elements variant was not read. Settled on 2026-12-25 in desktop Chrome: with the wallets option set to `never`, the form shows the card fields only.
- That `confirmPayment` with `redirect: "if_required"` never leaves the page for a card. Stripe's status page says the promise waits for authentication, which supports it, but the 3-D Secure page was not read. Settled on 2026-12-25 for the test card 4000 0027 6000 3184: the check opens over the page.
- That Stripe.js must be loaded from `js.stripe.com`. The security guide page returned the host lists but not that sentence.
- Settled in Part 5: `@stripe/stripe-js` 10.5.1 builds and loads with React 19 and Next 16.
- Whether Next's `experimental.sri` works with the bundler this project uses.
- Which image, font and script hosts the existing pages load. Settled in Part 5: the pages and the real Stripe.js load with no policy error in the browser tests. Settled on 2026-12-25: Stripe's card form with a real test key also loads with no policy error.
- `docs/specs/02-booking-without-card/verify.md` and `rationale.md`, `features/booking/code-dialog.tsx` and `EmailOutboxProcessor.java` were not read.
