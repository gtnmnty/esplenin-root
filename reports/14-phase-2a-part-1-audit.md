# Audit Report — Phase 2a Part 1, Read Bookings

Audited folder: `hotel-reservation/`, only the uncommitted changes on `feature/23-desk-reservations` (Spec 06 Part 1, AC-1 to AC-7 and AC-41). Parts 2 to 6 of Phase 2a are not built yet.
Date: 2026-12-27
Files reviewed: 18 changed or new files, plus the code they call
Status: all four fixed on the same day. For L-1 the owner agreed to show the building next to the room number. The text below describes the code before the fixes.

Paths below start at `hotel-reservation/src/main/java/com/esplenin/hotel_reservation/`, unless they say otherwise.

## Summary

| Severity | Count |
| --- | --- |
| Critical | 0 |
| High | 0 |
| Medium | 0 |
| Low | 4 |
| **Total** | 4 |

## Critical
None found

## High
None found

## Medium
None found

## Low

### L-1 — A room number alone does not identify a room

- **Category:** Functionality
- **Location:** `reservations/dto/StaffReservationRow.java` line 10, `reservations/dto/StaffReservationDetails.java` line 16, `rooms/RoomService.java` lines 21-25
- **Status:** Confirmed in the schema. Not seen in the demo data, which has one building per branch
- **Problem:** The search and the details show only the room number. Room numbers are unique per building, not per branch (`rooms_building_number_key` in `src/main/resources/db/migration/V1__init.sql` line 201), and `hotel_schema_v4.1.md` line 510 says that numbering restarts in each building. In a branch with two buildings, two different rooms can both show as "101". Rated Low, not Medium: Spec 06 AC-5 asks only for the room number, so the code follows the spec, and no booking can get a room until Part 3.
- **How to fix it:**
  1. Ask the owner whether the desk should see the building too. This changes Spec 06 AC-5 and AC-6.
  2. If yes, add the building name to both responses before Part 5 builds pages on them. The room list of Part 3 (AC-14) needs it for the same reason.
- **Solution:** None given, because it depends on the owner's answer.

### L-2 — A date that PostgreSQL cannot store gives 500

- **Category:** Functionality
- **Location:** `reservations/dto/StaffReservationSearchRequest.java` lines 20-21, used in `reservations/StaffReservationService.java` lines 77-78
- **Status:** Confirmed by running it. `{"checkInFrom":"-5000-01-01"}` and `{"checkInFrom":"+999999999-01-01"}` both answer 500 `INTERNAL_ERROR`, with "date out of range" and a stack trace in the log
- **Problem:** The two dates have no range check. Java accepts years that PostgreSQL does not. The input is wrong, so the answer should be 400. Only a signed-in employee with a handmade request can cause it, and no data is exposed.
- **How to fix it:**
  1. Move `FIRST_DATE` and `LAST_DATE` from the service to the request record, and make them public.
  2. Add the check below to the record, and use the moved constants in the service.
  3. Add an out-of-range date to `ac3_aBadFilterIs400`.
- **Solution** (the check was tried in a scratch copy: these dates then answer 400, and the 24 existing tests pass):

  Before:
  ```java
          LocalDate checkInFrom,
          LocalDate checkInTo) {

      public StaffReservationSearchRequest {
          text = text == null ? "" : text.trim();
      }
  ```
  After:
  ```java
          LocalDate checkInFrom,
          LocalDate checkInTo) {

      public static final LocalDate FIRST_DATE = LocalDate.EPOCH;
      public static final LocalDate LAST_DATE = LocalDate.of(9999, 12, 31);

      public StaffReservationSearchRequest {
          text = text == null ? "" : text.trim();
      }

      // PostgreSQL cannot store every date Java can.
      @AssertTrue(message = "must be between the years 1970 and 9999")
      boolean isCheckInRange() {
          return Stream.of(Optional.ofNullable(checkInFrom), Optional.ofNullable(checkInTo)).flatMap(Optional::stream)
                  .allMatch(date -> !date.isBefore(FIRST_DATE) && !date.isAfter(LAST_DATE));
      }
  ```
  New imports: `jakarta.validation.constraints.AssertTrue`, `java.util.Optional`, `java.util.stream.Stream`.

### L-3 — Search answers an unknown branch with an empty list

- **Category:** Functionality
- **Location:** `reservations/StaffReservationService.java` line 72
- **Status:** Confirmed by running it. A Super Admin who sends a random `branchId` gets 200 and no items
- **Problem:** The summary answers 404 for the same id (line 116). In the search, a wrong or old branch id looks like a branch without bookings. Only a Super Admin can reach this; every other role already gets 404. Spec 06 AC-2 does not name this case.
- **How to fix it:**
  1. Load the branch in `search`, as `summary` does.
  2. Add the case to `ac2_aSuperAdminOpensAnyBookingAndMustNameABranch`.
- **Solution** (tried in a scratch copy: it answers 404, and the 24 existing tests pass; it costs two small queries per search):

  Before:
  ```java
          UUID branchId = CurrentStaff.requestedBranch(wanted.branchId());
  ```
  After:
  ```java
          // Loaded only to answer 404 for a branch that does not exist.
          UUID branchId = branches.get(CurrentStaff.requestedBranch(wanted.branchId())).id();
  ```

### L-4 — A response type sits inside the payment service

- **Category:** Maintainability
- **Location:** `payments/PaymentService.java` lines 94-96, used in `reservations/dto/StaffReservationDetails.java` line 19
- **Status:** Confirmed
- **Problem:** `PaymentService.Refund` is sent to the browser as part of the booking details, but it is a nested record of a service. The project keeps response records in a `dto/` folder, as with `availability/dto/TaxLineResponse`, which the same response uses. Someone who adds a field for use inside the backend could publish it without noticing. Part 3 will probably extend this record for "Refund again".
- **How to fix it:**
  1. Create `payments/dto/RefundResponse.java` and delete the nested record.
  2. Use it in `PaymentService.refunds`, `StaffReservationDetails` and `StaffReservationMapper`.
- **Solution** (not compiled):

  Before:
  ```java
      /** A refund as staff see it. */
      public record Refund(long amountMinor, PaymentStatus status) {
      }
  ```
  After, in the new file:
  ```java
  package com.esplenin.hotel_reservation.payments.dto;

  import com.esplenin.hotel_reservation.payments.models.enums.PaymentStatus;

  /** A refund as staff see it. */
  public record RefundResponse(long amountMinor, PaymentStatus status) {
  }
  ```

## Top Priorities
1. L-1 — needs an owner decision before Parts 3 and 5 build on these responses
2. L-2 — bad input should answer 400, not 500
3. L-3 — a wrong branch must not look like an empty one
