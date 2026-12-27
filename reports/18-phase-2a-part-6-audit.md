# Audit Report — Phase 2a Part 6 desk dialogs

Audited folder: `C:/Users/Zhimo/AppData/Local/Temp/claude/s/348479788941/scratchpad/part6` (`git diff HEAD` plus untracked files)
Date: 2026-12-27
Files reviewed: all 15 changed or new files, plus the code they call (`lib/api.ts`, `modal.tsx`, `side-panel.tsx`, `form-field.tsx`, `ui.tsx`, `common.tsx`, `staff-shell.tsx`, `admin-page.tsx`). Backend: `DeskActionService`, `ReservationService`, `StaffReservationController`, `StaffReservationService`, `StaffReservationDetails`, `PaymentService`, `RefundService`, `GlobalExceptionHandler`, `ErrorCode`.
Status: nine fixed on the same day. A-7 and A-8 cannot happen before 2b and 2c; they are noted in Spec 06. The text below describes the code before the fixes.

Nothing was run. Every statement comes from reading the code. The root `.loop/plan-tasks.md` describes a Phase 1d task, so the decisions used here are those in Spec 06.

## Summary

| Severity | Count |
| --- | --- |
| Critical | 0 |
| High | 0 |
| Medium | 1 |
| Low | 10 |
| **Total** | **11** |

## Critical

None found.

## High

None found.

## Medium

### A-1 — The refund amount shown after Cancel or No Show can be wrong or missing

- **Category:** Functionality (money shown)
- **Location:** `features/front-desk/dialogs/action-dialog.tsx` lines 124-132 and 143; `messages/en/staff.json` line 394 (`closesUnpaid`)
- **Status:** Confirmed

**Problem:** The success text uses `booking.paidMinor`, the amount on the page before the request. The server works out the refund under its own lock (`PaymentService.refundAll`) and returns the new refund rows, but the text ignores them.
1. A guest pays the €300 balance after the dialog last loaded. The server refunds €450, and the desk reads "€150.00 is being refunded."
2. A guest has an open card payment that Stripe has already charged (AC-23). The dialog says "No money is held, so nothing is refunded." The server records and refunds the payment, and the success text mentions no refund.

The refund, the guest's email and the refund list in the details are right. Only these two texts are wrong, but staff may repeat them to the guest.

**How to fix it:**
1. Add up the refunds in the answer that were not in the booking before.
2. Reword `closesUnpaid` so it does not rule out a payment still on its way.
3. Add a test where the answer holds a larger refund than the page showed, and one with 0 held and a refund in the answer.

**Solution:**

Before:
```tsx
onDone(doneText(after, booking.paidMinor));
```
After:
```tsx
const known = new Set(booking.refunds.map((refund) => refund.id));
const refunded = after.refunds
    .filter((refund) => !known.has(refund.id))
    .reduce((sum, refund) => sum + refund.amountMinor, 0);
onDone(doneText(after, refunded));
```
Before:
```json
"closesUnpaid": "This closes the reservation for good. No money is held, so nothing is refunded. The guest gets an email."
```
After:
```json
"closesUnpaid": "This closes the reservation for good. No money is held now. A card payment still on its way is stopped or refunded. The guest gets an email."
```

## Low

### A-2 — A dialog can stay locked on "Sending…" past the 30-second limit

- **Category:** Reliability
- **Location:** `lib/api.ts` lines 49-66 and 72 (existing code); `features/front-desk/dialogs/action-dialog.tsx` lines 177-179; `features/front-desk/dialogs/booking-panel.tsx` line 102
- **Status:** Confirmed in code. How long a browser waits is Unconfirmed.

**Problem:** The 30-second signal covers the action's own requests. If the access token has expired, `api()` waits for `refreshOnce()`, which has no signal and no limit. On a stalled network that wait lasts until the browser gives up. This part makes it matter, because nothing closes the dialog while it sends, so only a page reload helps. Low, because it needs an expired token and a stalled network together.

**How to fix it:**
1. Stop waiting for the refresh when the caller's signal ends.
2. Do not abort the refresh itself. A lost rotation answer could end the session.

**Solution:**

Before:
```ts
if (error.code !== "UNAUTHENTICATED" || !(await refreshOnce())) throw error;
```
After:
```ts
if (error.code !== "UNAUTHENTICATED" || !(await orAborted(refreshOnce(), init.signal))) throw error;

/** Stops waiting when the signal ends. The work itself goes on. */
function orAborted<T>(work: Promise<T>, signal: AbortSignal | null | undefined): Promise<T> {
    if (!signal) return work;
    return Promise.race([
        work,
        new Promise<never>((_, reject) => {
            if (signal.aborted) reject(signal.reason);
            signal.addEventListener("abort", () => reject(signal.reason), { once: true });
        }),
    ]);
}
```

### A-3 — Browser Back to another branch drops a running action, and its answer can close a newer dialog

- **Category:** Concurrency
- **Location:** `features/front-desk/dialogs/use-action-dialog.tsx` lines 44-48 and 68-72; `features/front-desk/desk-context.tsx` line 92
- **Status:** Confirmed

**Problem:** A Super Admin's branch is in the address, so Back can change it while a dialog is sending. The dialog then unmounts.
- If the request fails or its result is unknown, nobody is told.
- If the admin returns before the answer, the dialog opens again with a new `running` ref and can send a second request. The server refuses it.
- If the admin has opened a dialog in the other branch, the first answer closes that one, even while it sends. `close()` changes whatever action is current.

**How to fix it:**
1. Close only the dialog the answer belongs to.
2. Keep the lost message as a known limit, or show the failure in the `said` area too.

**Solution:**

Before:
```tsx
setAction((last) => last && { ...last, open: false });
```
After:
```tsx
setAction((last) => (last && last.seq === current?.seq ? { ...last, open: false } : last));
```

### A-4 — The details stay locked after "Refund again" has already failed

- **Category:** Functionality
- **Location:** `features/front-desk/dialogs/booking-panel.tsx` lines 89-94 and 102
- **Status:** Confirmed

**Problem:** After a failure the message shows, but `repeating` is cleared only once every desk query has reloaded. Until then the panel cannot be closed and the button still says "Sending…", although nothing is being sent. On a slow network that is up to 30 more seconds after a 30-second timeout. `ActionDialog` handles this correctly with its "reloading" phase.

**How to fix it:**
1. Let the panel close once a failure is shown. `running` still blocks a second request.

**Solution:**

Before:
```tsx
if (!next && repeating) return;
```
After:
```tsx
if (!next && repeating && !failure) return;
```

### A-5 — A chosen room that leaves the list is still sent

- **Category:** Functionality
- **Location:** `features/front-desk/dialogs/action-dialog.tsx` lines 134-136 and 230-240
- **Status:** Confirmed (react-hook-form 7.92.0 keeps the value of a radio that was removed)

**Problem:** The room list reloads every minute and on focus. If the chosen room disappears, no radio is selected, but the form still holds its id. "Assign room" then sends the hidden choice instead of asking for a room. The server normally answers `ROOM_TAKEN`. If the room became free again meanwhile, it is assigned although it was not on screen.

**How to fix it:**
1. Check the choice against the list on screen before sending.
2. Test it: choose a room, reload without it, press the button, and expect "Choose a room." and no request.

**Solution:**

Before:
```tsx
if (running.current || !booking) return;
running.current = true;
```
After:
```tsx
if (running.current || !booking) return;
if (kind === "assign" && !free.some((room) => room.id === values.roomId)) {
    form.setError("roomId", { message: "roomRequired" }, { shouldFocus: true });
    return;
}
running.current = true;
```

### A-6 — A reload during sending can show the person's own change as a refusal

- **Category:** Concurrency
- **Location:** `features/front-desk/dialogs/action-dialog.tsx` lines 82-96, 137-141 and 222
- **Status:** Confirmed in code. The time window is small.

**Problem:** The booking is frozen only after the answer arrives. If the minute or focus reload returns after the server has committed but before the action's answer, the open dialog shows the alert "This reservation is cancelled. It can no longer be changed." It cannot be closed at that moment. The success text follows later.

**How to fix it:**
1. Freeze the booking when sending starts and release it on failure.

**Solution:**

Before:
```tsx
setFailure(undefined);
try {
    const after = await endOnSignOut(queryClient, request(values));
    setDoneWith(booking);
```
After:
```tsx
setFailure(undefined);
setDoneWith(booking);
try {
    const after = await endOnSignOut(queryClient, request(values));
```
And first in the `catch`:
```tsx
setDoneWith(undefined);
```

### A-7 — A checked-in booking would be offered every action, with an untrue refusal (needed for 2b)

- **Category:** Functionality
- **Location:** `features/front-desk/sections/actions.ts` lines 15-27; `features/front-desk/desk-api.ts` lines 32-84; `messages/en/staff.json`, `BOOKING_CLOSED`
- **Status:** Confirmed. Not reachable today, because nothing in the backend sets `checked_in_at` before 2b.

**Problem:** The server refuses Release, Cancel and No Show once the guest is checked in. Neither the row nor the details carry that fact, so the page offers all three. Cancel would answer "This reservation is closed and can no longer be changed." on a booking that still shows as Approved, with the button still active.

**How to fix it:**
1. In 2b, add `checkedIn` to `StaffReservationRow` and `StaffReservationDetails`, and to the Zod schema.
2. Refuse in `refusalOf`, with its own state text.
3. Record this in Spec 06 or the 2b spec now.

**Solution:**

Before:
```ts
if (!open) return "status";
```
After (2b, with the new field and a "checkedIn" text):
```ts
if (!open) return "status";
if (checkedIn) return "checkedIn";
```

### A-8 — "Refunded automatically" is untrue for cash and transfer (needed for 2c)

- **Category:** Functionality (text)
- **Location:** `messages/en/staff.json` lines 393 and 408; `features/front-desk/dialogs/action-dialog.tsx` lines 263-265
- **Status:** Confirmed. Not reachable today, because no code records manual payments before 2c.

**Problem:** Refunds of cash, transfer and external card payments stay `PENDING` until staff pay them out and record them (AC-22). The dialog would say the money is refunded automatically, so staff might not hand it over. In addition, `paidMinor` does not subtract waiting refunds, while `refundAll` does. An open booking with a waiting refund would show too much.

**How to fix it:**
1. In 2c, have the server send the held amount split into card and manual.
2. Show one text for each part. Until then, add this to the 2c notes in Spec 06.

**Solution:**

Before:
```json
"closes": "… The {amount} held is refunded automatically, and the guest gets an email."
```
After (2c):
```json
"closes": "… {amount} goes back to the guest's card automatically, and the guest gets an email.",
"closesManual": "{amount} was not paid by card here. Return it to the guest and record the refund."
```

### A-9 — The refusal of "Refund again" leaves out that the refund arrived after all

- **Category:** Functionality (text)
- **Location:** `messages/en/staff.json` line 418; backend `RefundService.recordIfStripeHasIt` lines 66-71 and `PaymentService.repeatRefund` lines 125-127
- **Status:** Confirmed

**Problem:** Before repeating, the server asks Stripe about a failed refund whose answer was lost. If Stripe has it, the row becomes "Being processed" or "Refunded" and the request gets `REFUND_NOT_REPEATABLE`. The page then says: "It may have been already, or the payment is disputed." The good outcome is missing, and staff may suspect a dispute.

**How to fix it:**
1. Name this cause and point to the status, which has just been reloaded.
2. Update the text in `e2e/desk-actions.spec.ts`.

**Solution:**

Before:
```json
"REFUND_NOT_REPEATABLE": "This refund cannot be repeated. It may have been already, or the payment is disputed."
```
After:
```json
"REFUND_NOT_REPEATABLE": "This refund cannot be repeated. Check its status: it may have gone through after all, it may have been repeated already, or the payment is disputed."
```

### A-10 — The mock closes a booking differently from the server

- **Category:** Tests
- **Location:** `e2e/desk-mock.ts` lines 241-251
- **Status:** Confirmed

**Problem:** After Cancel or No Show the mock sets `paidMinor: 0` and `REFUNDED`, and leaves `balanceMinor` at 30000. The server counts only refunds that succeeded, so it still answers the paid amount and its former payment status, with balance 0. With nothing paid, the mock also adds a refund of 0, which the server never creates. The tests therefore never show what staff really see after a cancel, and a fix for A-1 would be tested against wrong data.

**How to fix it:**
1. Leave the paid amount and payment status as they are, and set the balance to 0.
2. Add a refund only when money is held.

**Solution:**

Before:
```ts
paymentStatus: "REFUNDED",
paidMinor: 0,
refunds: [...refunds(), { id: "f9", amountMinor: row.paidMinor, status: "PENDING", canRepeat: false }],
```
After:
```ts
// The refund is still waiting, so the paid amount stays. A closed booking owes nothing.
balanceMinor: 0,
refunds: row.paidMinor > 0
    ? [...refunds(), { id: "f9", amountMinor: row.paidMinor, status: "PENDING", canRepeat: false }]
    : refunds(),
```

### A-11 — No test covers dialogs and messages when the person or branch changes

- **Category:** Tests
- **Location:** `features/front-desk/dialogs/use-action-dialog.tsx` lines 44 and 55; `e2e/desk-pages.spec.ts` lines 524-547; `e2e/desk-actions.spec.ts`
- **Status:** Confirmed

**Problem:** `FrontDeskProvider` sits outside the keyed `Shell`, so the `scope` check is the only thing that hides an open dialog (guest name, typed note) and the success text from the next employee or branch. The existing test of a second person covers the panel and the search box only. Removing the `scope` check would leave every test green.

**How to fix it:**
1. Repeat that test with an open Cancel dialog with a typed note, and with a success text on screen.
2. Add a Super Admin test that goes Back to another branch while a request is held. It also covers A-3.

**Solution:**

Before: no such test.
After:
```ts
test("the next person sees neither the open dialog nor what was done", async ({ context, page }) => {
    const desk = await signInAs(context, "RECEPTIONIST");
    await page.goto(queue);
    await fromMenu(page, "ES-1001", "Cancel reservation");
    await dialog(page).getByRole("button", { name: "Cancel reservation" }).click();
    await expect(said(page, "ES-1001 is cancelled.")).toBeVisible();
    await fromMenu(page, "ES-1002", "Cancel reservation");
    await dialog(page).getByLabel("Internal note (optional)").fill("Private");
    desk.employee = { id: "e2", fullName: "Sam Ode" };
    await page.evaluate(() => window.dispatchEvent(new Event("visibilitychange")));
    await expect(page.getByRole("button", { name: /Sam Ode/ })).toBeVisible();
    await expect(dialog(page)).toHaveCount(0);
    await expect(page.getByText("ES-1001 is cancelled.")).toHaveCount(0);
});
```
`start` clears the former text, so the success text needs its own switch, without the second dialog.

## Top Priorities

1. **A-1** — Take the refunded amount from the server's answer. Fix the mock (A-10) with it, or the test proves nothing.
2. **A-2** — Limit the wait for the session refresh, because the dialogs cannot be closed while they send.
3. **A-3, A-4, A-6** — Each is a change of one to three lines in the new code.
4. **A-7, A-8** — No change now. Write them into the 2b and 2c specs so they are not forgotten.

**Checked, no finding**
- **Actions offered:** Status and date rules match the server for Pending, Approved, Cancelled and No Show, before, on and after the check-in date. With an unknown date, or after a failed refresh, the server decides. A Super Admin's booking uses its own branch's date.
- **One request:** The `running` ref stops a double click and a second Enter. No action is retried after a timeout or a lost connection.
- **Unknown results:** Timeouts, 5xx answers without a known code and unreadable answers all give the "not known" text, then a reload. "Nothing was changed" appears only for 4xx answers.
- **Stale data:** A stored answer replaces older loads, and a reload follows. Query keys include the employee.
- **Privacy:** Notes and reasons travel only in the request body. The guest's manage page and email do not contain the note, so "Only staff see this note" is true.
- **Disputed payments:** They are left out of both the amount shown and the refund.
- **Row menu:** Its other users pass their own callbacks and work unchanged.
- **Messages:** Every new key is used, and every problem code has a text.

**Not checked:** No browser, screen reader, build or test was run, so focus and announcements were judged from the code and the existing tests only.

Critical 0, High 0, Medium 1, Low 10.
