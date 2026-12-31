# Audit Report — Staff accounts, Part 1 (Phase 3a)

Audited folder: `hotel-reservation/` (`feature/staff-accounts-invite`, uncommitted changes on top of `main` at `adabd48`)
Date: 2026-12-31
Files reviewed: 17 changed production files (11 changed and 6 new), and the 3 changed test files. Also the sign-in, session, outbox and branch code they rely on.

The same session that wrote this code audited it, so a review by a fresh model is still worth it. No code was changed and no test was run for this audit. "Confirmed" means confirmed by reading the code. Backend files are under `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/` unless written in full.

## Summary

| Severity | Count |
| --- | --- |
| Critical | 0 |
| High | 0 |
| Medium | 1 |
| Low | 4 |
| **Total** | 5 |

## Critical

None found

## High

None found

## Medium

### M-1 — An invitation carries typed text to an address nobody checked

- **Category:** Security
- **Location:** `hotel-reservation/src/main/resources/templates/email/employee-invitation.html` line 5; `auth/PasswordService.java` lines 154-155; `auth/StaffAccountService.java` lines 91-93
- **Status:** Confirmed
- **Problem:** The invitation starts with "Hello {name},", and the inviter types both the name (up to 150 characters) and the address. HTML is escaped, but plain text such as a web address stays, and many mail programs turn it into a link. A Manager, or someone using a Manager's session, can so send their own text from the hotel's address to anyone. New invitations have no cap (accepted in Spec 12). The same hole was closed for guest emails on 2026-12-30, because the desk does not check the address first. "Emails to employees keep it" was decided when only the first Super Admin was invited, from the command line. Not High, because it needs a Manager or Super Admin account, and each invitation is audited.
- **How to fix it:**
  1. Greet without the name in the invitation, as the guest emails do. The password reset can keep it: it goes only to an active account.
  2. Change `EmailOutboxTests` line 101, which expects the name in the invitation.
  3. The owner decides, because it changes a recorded decision. Update the tracker line with it.
- **Solution:**

  Before:
  ```html
  <p th:text="#{email.greeting(${name})}"></p>
  ```
  After:
  ```html
  <p th:text="#{email.greetingGuest}"></p>
  ```

## Low

### L-1 — The inviter and the branch are not checked again when the account is saved

- **Category:** Functionality
- **Location:** `auth/StaffAccountService.java` lines 83-97 and 110-129
- **Status:** Unconfirmed — it cannot happen through the app yet: no endpoint suspends an employee or closes a branch
- **Problem:** The role and branch of the inviter are read when the request starts, and the branch is checked before the transaction (line 87). Once Part 2 is built, a Manager who is suspended or moved at that moment can still create an account or send a link. Spec 12 asks for the second check in its Part 2 step ("each action locks the acting and the target account"), and these two actions are easy to miss there. A branch closed at that moment (Phase 4) has the same gap.
- **How to fix it:**
  1. In Part 2, use the shared "lock and check the actor again" step in `invite` and `resendInvitation` too. For `invite` there is only the actor to lock.
  2. Add a test for a Manager who is suspended while their invitation waits.
  3. When closing a branch is built, make it and `invite` lock the branch row.

### L-2 — A name can be invisible or hold line breaks

- **Category:** Functionality
- **Location:** `auth/dto/InviteEmployeeRequest.java` lines 18-19 and 27
- **Status:** Confirmed
- **Problem:** `strip()` and `@NotBlank` do not count a no-break space or a zero width space as blank, so a name made only of those is saved. Line breaks and other control characters inside a name pass too. The person then has an empty or broken row in the list, and an empty name wherever the desk pages show who did something. `StaffBookingRequest` has the same rule for guest names.
- **How to fix it:**
  1. Refuse control characters, which includes the zero character, and ask for at least one letter or digit.
  2. Add both cases to `ac6_fieldsAreChecked`.
- **Solution:**

  Before:
  ```java
  @NotBlank @MaxCharacters(150) @Pattern(regexp = "[^\\x00]*", message = "must not contain a zero character")
  String fullName,
  ```
  After:
  ```java
  @NotBlank @MaxCharacters(150) @Pattern(regexp = "\\P{Cc}*", message = "must not contain control characters")
  @Pattern(regexp = "(?s).*[\\p{L}\\p{N}].*", message = "must contain a letter")
  String fullName,
  ```

### L-3 — The list of a branch that does not exist is empty instead of 404

- **Category:** Functionality
- **Location:** `auth/StaffAccountService.java` lines 70-79
- **Status:** Confirmed
- **Problem:** A Super Admin who asks for an unknown branch id gets 200 with an empty list. The desk search answers 404 for the same mistake (`StaffReservationService.search`). An old link or a wrong id then looks like a branch without staff.
- **How to fix it:**
  1. Look the branch up when one is asked for. `branches.get` answers 404 for an unknown id and still finds closed branches.
  2. Add the case to the list tests.
- **Solution:**

  Before:
  ```java
  UUID branchId = wanted.branchId() == null ? CurrentStaff.branchScope().orElse(null)
          : CurrentStaff.requestedBranch(wanted.branchId());
  ```
  After:
  ```java
  // Also answers 404 for a branch that does not exist.
  UUID branchId = wanted.branchId() == null ? CurrentStaff.branchScope().orElse(null)
          : branches.get(CurrentStaff.requestedBranch(wanted.branchId())).id();
  ```

### L-4 — Two helpers still exist twice

- **Category:** Maintainability
- **Location:** `reservations/CheckoutIntentService.java` lines 599-606; `hotel-reservation/src/test/java/com/esplenin/hotel_reservation/StaffAccountTests.java` lines 448-455
- **Status:** Confirmed
- **Problem:** `Constraints.violates` is now the shared check for a broken database rule, but `CheckoutIntentService` keeps its own `isConstraint`. In the tests, `awaitTwoLockWaiters` is a third copy of a wait loop (`PasswordFlowTests`, `RefundCorrectionEdgeTests`), and it asks the database without a pause, while the copy in `PasswordFlowTests` sleeps 20 ms.
- **How to fix it:**
  1. Use `Constraints.violates` in `CheckoutIntentService` and delete `isConstraint`. The shared one also reads the message, so run the checkout tests.
  2. Sleep between the queries in `StaffAccountTests`, or move the loop to one shared test helper.

## Top Priorities
1. M-1 — the hotel's own address can carry anyone's text; one line fixes it, but the owner decides
2. L-1 — must be part of Part 2, or a suspended Manager can still invite for a moment
3. L-3 — one line, and the pages of Part 3 will use this answer
4. L-2 — cheap now, before Part 2 adds the same name rule to Edit
