# Ideas to improve Esplenin

Improvements to consider before launch, collected in the rederive sessions. Every idea has a short part. An idea that is worth building also has a **Scenario** and **Expected**, so an agent can reproduce the problem and prove the fix.

Backend paths are relative to `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/`. New sessions add ideas at the end of the list and continue the numbers.

| ID | Idea | Status |
|---|---|---|
| IMP-1 | Forgot password answers at the same speed for every address | Approved 2026-12-30, build before staging |
| IMP-2 | Receipt uploads that survive a crash | Approved 2026-12-30, build before staging |
| IMP-3 | The history link works in the background | Approved 2026-12-30, build before staging |
| IMP-4 | The checkout stops telling strangers about an email address | Approved 2026-12-30 (option A), build before staging |

Status is one of: Open, Needs a decision, Approved (date), Fixed (date and pull request), Rejected (date and reason).

## For the agent that builds an idea

1. Run the scenario on the current code first. If the problem does not show, stop and report it.
2. Turn the scenario into a failing test, then build the change until it passes.
3. If a spec describes the current behavior, get the owner's approval before you change it.
4. Use local or test services only, never production or live keys.
5. Update the status in the table.

## Added 2026-12-30

Checked against backend `6636918`.

### IMP-1. Forgot password answers at the same speed for every address (gap)

- **Today:** `auth/PasswordService::requestReset` does all its work before it answers. For an active account that means a new token and an email in the queue; for an unknown address, one lookup. The text of the answer is the same, the time is not, so a stranger can find out who has a staff account.
- **Change:** take the rate limit first, as now, then hand the address to a small background worker and answer 202. The worker looks up the account and does what `sendLink` does today, in one transaction. A limited in-memory queue is enough: if the app stops, the person asks again. No migration.
- **Watch out:** a full queue must give the same answer for every address. The worker's errors no longer reach the caller, so log the error class, never the address or the link. `sendLink` also sends the first Super Admin invitation; leave that call as it is.
- **Proof:** measured in a throwaway copy with MockMvc and a test database, 30 requests of each kind. Active account: median 14.0 ms, fastest 12.0 ms. Unknown address: median 5.1 ms, slowest 7.1 ms.

**Scenario**

1. Create an active staff account `anna@hotel.test`. `nobody@hotel.test` has no account.
2. In a second database session, make writes to the token table wait. Reads still pass:

   ```sql
   BEGIN;
   LOCK TABLE verification_tokens IN SHARE MODE;
   ```

3. Send `POST /api/v1/auth/forgot-password` for both addresses, each from its own IP, and time the answers.
4. After 3 seconds, run `ROLLBACK;`.

**Expected**

| | Today | After the fix |
|---|---|---|
| `nobody@hotel.test` | 202 at once (8 ms measured) | 202 at once |
| `anna@hotel.test` | 202 only after the rollback (3 s measured) | 202 at once |

- After the rollback, `anna@hotel.test` has exactly one waiting email and `nobody@hotel.test` has none.
- The fourth request for one email and the sixth from one IP within 15 minutes still get 429, for unknown addresses too.
- With a full queue, both addresses get the same answer.
- Tests in `PasswordFlowTests` that read the email right after the request must wait for the worker.

### IMP-2. Receipt uploads that survive a crash

- **Idea (yours):** a job deletes receipt photos that no payment uses once they are an hour old. The safer way to do it is also yours, from Verdant idea 27: save a "pending" row with the file name before the upload.
- **Today:** `reservations/DeskActionService::recordTransfer` uploads the photo, saves the payment, then deletes the photo if no payment names it. If the server stops between the upload and the save, the photo stays at Cloudinary for good, with a guest's name and bank details on it. The same happens when the delete fails. Spec 09 accepts this under Known limits.
- **Change:**
  1. Choose the file name in the app and save a row with it in a small new table, state `UPLOADING`, before the upload.
  2. Upload under that name.
  3. In the transaction that saves the payment, delete the row, but only while it is still `UPLOADING`. If it is not, refuse the save: the job has taken the file.
  4. A job takes rows older than an hour and sets them to `DELETING` in a transaction of its own. Then it deletes the file and, last, the row. The next run also picks up rows left in `DELETING`.
- **Why not list the Cloudinary folder:** a job that deletes "every file my database doesn't know" would delete the real receipts of another environment that shares the folder. With rows, the job only touches files that its own database started to upload.
- **Decided (owner, 2026-12-30):** the new table is approved, to be built before staging. Update `hotel_schema_v4.1.md` with it, and add the migration, the entity and the table's owner in `context/architecture.md`.
- **Watch out:**
  - `payments/CloudinaryClientGateway::delete` throws when Cloudinary says the file does not exist. The job must treat that as done, because the server may have stopped before the upload.
  - Call Cloudinary with no database transaction open, as everywhere else.
  - The hour must stay far longer than an upload and a save can take. Make it a setting under `app.cloudinary`.
  - Keep the delete right after a refused save. The job is only for what that delete misses.
- **Proof:** read in the code and in Spec 09. Not run.

**Scenario** (use a test Cloudinary account with its own folder)

1. Take a booking that can receive a bank transfer. In a second database session, lock its row, so the save has to wait after the upload:

   ```sql
   BEGIN;
   SELECT id FROM reservations WHERE id = '<reservation id>' FOR UPDATE;
   ```

2. Record a bank transfer with a receipt for that booking on the desk page.
3. Wait until the photo is in the Cloudinary folder, then kill the Java process (`taskkill /F /PID <pid>`). A normal stop is not enough.
4. Run `ROLLBACK;` and start the app again.
5. After the fix only: set the row's creation time back 2 hours and wait for the job.

**Expected**

- Today: the photo stays in the folder and no row in `payments` names it.
- After the fix: the job deletes the photo and its row.

In the test suite, with a fake `CloudinaryGateway`:

| Case | Expected |
|---|---|
| Row 2 hours old, state `UPLOADING` | File and row deleted |
| Row 30 minutes old | Nothing happens |
| Row 2 hours old, file does not exist | Row deleted |
| Cloudinary fails for one file | Its row stays for the next run, the other files are deleted |
| Payment saved | No row left, and the job never touches the file, also after a correction |
| Job takes the row just before the payment is saved | The save is refused and no payment names a deleted file |

No file name may appear in the log.

### IMP-3. The history link works in the background

- **Idea (yours):** move the lookup to a worker, so the request does the same work for every address.
- **Today:** `reservations/BookingHistoryService::requestLink` does the lookup, the token and the email inside the request, then `waitOutMinResponse` holds every answer back to 500 ms. When the work takes longer than that, only an address with a booking gets slower, and a stranger learns who has stayed at the hotel. Every request also keeps a server thread for half a second.
- **Change:** use the worker of IMP-1. Take the rate limits first, hand over the address, answer 202. Then remove `waitOutMinResponse` and the setting `app.booking.history-link-min-response`.
- **Decided (owner, 2026-12-30):** the change to Spec 05 is approved: the 500 ms minimum and its setting go away, because the lookup moves to the background. Change the spec in the same work as the code, not before, so that it never describes something the app does not do. The minimum is named in the values table of `docs/specs/05-booking-history.md` and in the booking history line of `context/architecture.md`.
- **Watch out:** the points about a full queue and logging in IMP-1 apply here too.
- **Proof:** measured in the same setup as IMP-1. On a normal day both kinds take about 503 ms. With a slow database they differ by 2 seconds.

**Scenario**

1. `guest@example.test` has a booking. `nobody@example.test` has none.
2. In a second database session:

   ```sql
   BEGIN;
   LOCK TABLE guest_tokens IN SHARE MODE;
   ```

3. Send `POST /api/v1/history/link` for both addresses, each from its own IP, and time the answers.
4. After 3 seconds, run `ROLLBACK;`.

**Expected**

| | Today | After the fix |
|---|---|---|
| `nobody@example.test` | 202 after 500 ms | 202 at once |
| `guest@example.test` | 202 only after the rollback (2.5 s measured) | 202 at once |

- After the rollback, `guest@example.test` has one new link and one waiting email. `nobody@example.test` has neither.
- The limits still answer 429 (3 per email and 5 per IP in 15 minutes), with and without bookings.
- In `BookingHistoryLinkTests`, the tests of the 500 ms minimum go away, and tests that read the email must wait for the worker.

### IMP-4. The checkout stops telling strangers about an email address (gap)

- **Today:** `reservations/CheckoutIntentService::create` checks the typed email before anyone has proved it is theirs. The answer 409 `UNPAID_LIMIT_REACHED` says that this person has 2 unpaid bookings, and 409 `OUTSTANDING_BALANCE` that they owe the hotel money. The page shows a neutral text, but the code is in the response. On 2026-12-24 you accepted that the two can be told apart (Spec 02).
- **Change:** for pay after checkout, leave both checks to `verify`, which already runs them again after the correct email code. Only the owner of the inbox then sees the refusal, but a real guest hears of it one step later.
- **Decided (owner, 2026-12-30):** option A, to be built before staging. Pay after checkout is fixed. Card payment sends no email code, so there the balance check still answers before anyone has proved the email is theirs: a stranger can still find out that an address has an open balance. That risk is accepted. Record it in Spec 02 and Spec 03, so nobody takes it for a bug.
- **Not chosen:** one general code for a refused email on the card path, an email code before card payment, or no change.
- **Watch out:**
  - The balance check sits in `ReservationService::requireBookable`, which `verify` and staff bookings also use. Leave it out only at step 1, and only for pay after checkout. Step 1 must still check the branch and the payment option.
  - Change the spec first: Spec 02 AC-11, AC-12 and AC-14 describe both refusals at step 1. `CheckoutIntentTests` tests them there.
  - `/book` already shows both refusals when they come from the code step (Spec 02 AC-56, `features/booking/code-dialog.tsx`), so it should need no change. Confirm that with a real backend.
- **Proof:** read in the code. Not run.

**Scenario**

1. Prepare three addresses: `guest@example.test` with 2 active unpaid pay-after-checkout bookings, `debtor@example.test` with an `OPEN` row in `outstanding_balances`, and `nobody@example.test` with neither.
2. For each address, send `POST /api/v1/checkout-intents` with `PAY_AFTER_CHECKOUT` for a free room, with a new `Idempotency-Key` and its own IP.
3. For each checkout that was created, send a wrong code to `POST /api/v1/checkout-intents/{id}/verify`, then the correct code from the email.
4. Repeat step 2 for `debtor@example.test` with `FULL_PAYMENT`.

**Expected**

| Step | Address | Today | After the fix |
|---|---|---|---|
| 2 | `guest@example.test` | 409 `UNPAID_LIMIT_REACHED` | 201 |
| 2 | `debtor@example.test` | 409 `OUTSTANDING_BALANCE` | 201 |
| 2 | `nobody@example.test` | 201 | 201, with the same fields as the other two |
| 3, wrong code | All with a checkout | 400 `CODE_INVALID` | 400 `CODE_INVALID` for all three |
| 3, correct code | `guest@example.test` | No checkout to verify | 409 `UNPAID_LIMIT_REACHED` |
| 3, correct code | `debtor@example.test` | No checkout to verify | 409 `OUTSTANDING_BALANCE` |
| 3, correct code | `nobody@example.test` | 204, booked | 204, booked |
| 4 | `debtor@example.test` | 409 `OUTSTANDING_BALANCE` | 409 `OUTSTANDING_BALANCE` (accepted risk) |

- After a refusal at the correct code, no reservation is saved, `booked_rooms` has not changed, and the code is still valid.
- Two checkouts of one address with 1 unpaid booking, verified at the same moment, still end with 2 unpaid bookings, not 3.
- Staff bookings still refuse an address with an open balance.

## Suggested order

Build all four before staging, each on its own branch. Now is a good time: Phase 2d is merged and 2e has no spec yet.

1. **IMP-1, then IMP-3:** one worker serves both. IMP-1 comes first because its leak shows on a normal day.
2. **IMP-4:** small, and the checkout is then tested in staging in its final form.
3. **IMP-2:** the largest. Build it before 2e if you can, because 2e will probably change the same desk code.
