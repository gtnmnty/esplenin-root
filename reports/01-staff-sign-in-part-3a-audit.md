# Audit Report — Staff Sign-in Part 3a

Audited folder: C:\Users\Zhimo\Documents\Projects\Software\Java\Esplenin\hotel-reservation\src\main\java\com\esplenin\hotel_reservation
Date: 2026-12-01
Files reviewed: 30

Scope: the changes on backend branch `feature/auth-sign-in` compared with `origin/main`, including the uncommitted review fixes. That covers `auth/`, `security/`, `audit/AuditService`, `config/AppProperties`, `exceptions/`, `application.yaml` and `V2__employees_first_failed_login.sql`, plus the entities they use (`Employee`, `RefreshToken`, `EmployeeStatus`, `BaseEntity`). The owner listed some behaviors as intended: the lock rules, the generic 401 while locked, `ACCOUNT_NOT_ACTIVE` shown only after a correct password, the in-memory rate limit, the client IP taken from `getRemoteAddr()`, the database check on every request, no grace window on the refresh family, the cookie attributes, CSRF through `csrf.spa()`, CORS refusing unknown origins, and 404 for another branch's record. The code was checked against each of these, and it does what was intended. Two known and accepted findings are not repeated here: unknown emails answer faster, and every sign-in bumps `employees.version`.

## Summary

| Severity | Count |
| --- | --- |
| Critical | 0 |
| High | 0 |
| Medium | 0 |
| Low | 5 |
| **Total** | 5 |

## Critical
None found

## High
None found

## Medium
None found

## Low

### L-1 — CSRF cookie has no `__Host-` prefix

- **Category:** Security
- **Location:** `security/SecurityConfig.java` lines 96-102
- **Status:** Unconfirmed. An attack needs a way to write cookies for the API host, such as a sibling subdomain or a cookie set over plain HTTP. HSTS with `includeSubDomains` (lines 70-72) makes this harder. Whether the deployed domains allow it could not be checked.
- **Problem:** Double-submit CSRF only works if an attacker cannot set the `XSRF-TOKEN` cookie. Under its default name the cookie can be overwritten from a sibling subdomain, and then the attacker knows the value the header must carry. The auth cookies already use `__Host-` and `__Secure-` (`auth/AuthCookies.java` lines 18-19), so the CSRF cookie is the only one without this protection. This is Low and not Medium because the attack needs control of a related host first.
- **How to fix it:**
  1. Name the CSRF cookie `__Host-XSRF-TOKEN` and set its path to `/` explicitly. `__Host-` requires Secure, `Path=/` and no Domain.
  2. Make the frontend read the new cookie name. The header name `X-XSRF-TOKEN` stays the same.
  3. Update `CsrfDoubleSubmitTests` and `AuthFlowTests`, which use the cookie name.
- **Solution:**

  Before:
  ```java
  CookieCsrfTokenRepository repository = CookieCsrfTokenRepository.withHttpOnlyFalse();
  repository.setCookieCustomizer(cookie -> cookie.secure(true).sameSite(properties.cookie().sameSite()));
  return repository;
  ```
  After:
  ```java
  CookieCsrfTokenRepository repository = CookieCsrfTokenRepository.withHttpOnlyFalse();
  repository.setCookieName("__Host-XSRF-TOKEN");
  repository.setCookiePath("/");
  repository.setCookieCustomizer(cookie -> cookie.secure(true).sameSite(properties.cookie().sameSite()));
  return repository;
  ```

### L-2 — Signing in again leaves the browser's previous session active

- **Category:** Security
- **Location:** `auth/AuthController.java` lines 49-58; `auth/SessionService.java` lines 48-54
- **Status:** Confirmed. Whether this should change is the owner's decision, because the spec in `context/` does not cover it.
- **Problem:** `sessions.start` always creates a new refresh family. When a browser that is already signed in signs in again (as the same or another employee), the new cookies overwrite the old ones, but the old family stays active in `refresh_tokens` for up to 7 days. A copy of the old refresh token taken earlier keeps working. The user cannot end that session either, because sign-out only revokes the family named by the current cookies. The refresh cookie is scoped to `/api/v1/auth/session` (`AuthCookies.java` line 20) and is not sent to `/sign-in`, so the old family can only be found through the access cookie, and only while that cookie is still valid.
- **How to fix it:**
  1. In `signIn`, take the current principal, if there is one.
  2. After a successful sign-in, revoke that principal's family with the existing `SessionService.signOut`.
  3. Add a test: sign in twice in the same cookie jar, and check that the first refresh token is refused.
- **Solution:**

  Before:
  ```java
  EmployeeResponse signIn(@Valid @RequestBody SignInRequest body, HttpServletRequest request,
          HttpServletResponse response) {
      // NGINX decides which client-IP header to trust; Tomcat then reports that address here (Part 5).
      SignInService.SignedIn signedIn = signIn.signIn(body.email(), body.password(), request.getRemoteAddr());
      cookies.write(response, signedIn.session(), sessions.accessTtl());
  ```
  After:
  ```java
  EmployeeResponse signIn(@Valid @RequestBody SignInRequest body, HttpServletRequest request,
          @AuthenticationPrincipal StaffPrincipal previous, HttpServletResponse response) {
      // NGINX decides which client-IP header to trust; Tomcat then reports that address here (Part 5).
      SignInService.SignedIn signedIn = signIn.signIn(body.email(), body.password(), request.getRemoteAddr());
      if (previous != null) {
          // The new cookies replace the old ones, so end the session they belonged to.
          sessions.signOut(null, previous.sessionFamilyId());
      }
      cookies.write(response, signedIn.session(), sessions.accessTtl());
  ```

### L-3 — Password length is limited in characters, while BCrypt is limited in bytes

- **Category:** Functionality
- **Location:** `auth/dto/SignInRequest.java` line 9; `auth/SignInService.java` lines 31-32 and 138-144
- **Status:** Unconfirmed. The code that sets passwords (invitation and reset) does not exist yet, so it is not known whether it will accept passwords over 72 UTF-8 bytes.
- **Problem:** `@Size(max = 64)` counts characters. `passwordMatches` refuses anything over 72 UTF-8 bytes. A password of 64 CJK or accented characters can be up to 192 bytes, so it passes validation but can never match. If the future set-password flow accepts such a password, that employee could never sign in, and would only ever see `INVALID_CREDENTIALS`.
- **How to fix it:**
  1. When the set-password flow is built, refuse passwords over 72 UTF-8 bytes there, with a validation error.
  2. Keep the same rule in both places, for example as a shared constant or validator in `validation/`, so the sign-in limit and the set-password limit cannot drift apart.
  3. Add a test for a password whose character count is within the limit but whose UTF-8 bytes exceed 72.

### L-4 — Access tokens set `nbf`, and the parser allows no clock skew

- **Category:** Functionality
- **Location:** `security/JwtService.java` lines 40-46 and 63-65
- **Status:** Unconfirmed. There is only one API instance today (see the `shortcut:` note in `InMemorySignInRateLimiter.java` lines 14-18), so the problem cannot happen yet.
- **Problem:** A token is issued with `iat` and `nbf` set to the issuing instance's clock, and the parser accepts no skew. Once there is more than one instance, an instance whose clock is a few milliseconds behind will refuse a token that was just issued. The request then looks anonymous, gets a 401 and makes the frontend refresh. With no grace window on refresh, those extra rotations make a reuse sign-out more likely.
- **How to fix it:**
  1. Allow a small skew in the parser. JJWT 0.13 has `JwtParserBuilder.clockSkewSeconds(long)`.
  2. Put the value in `AppProperties.Jwt` instead of hard-coding it, if the owner wants it configurable.
- **Solution:**

  Before:
  ```java
  .requireAudience(AUDIENCE)
  .clock(() -> Date.from(clock.instant()))
  .build();
  ```
  After:
  ```java
  .requireAudience(AUDIENCE)
  .clock(() -> Date.from(clock.instant()))
  .clockSkewSeconds(CLOCK_SKEW_SECONDS) // e.g. private static final long CLOCK_SKEW_SECONDS = 5;
  .build();
  ```

### L-5 — The "employee can hold a session" check is written twice

- **Category:** Maintainability
- **Location:** `auth/SessionService.java` lines 73-75 and 108-110
- **Status:** Confirmed
- **Problem:** `refresh` and `authenticate` each filter on `e.getStatus() == EmployeeStatus.ACTIVE`. If the rule changes later (for example a new status, or the lock also blocking sessions), one copy may be updated and the other missed, so refresh and per-request checks would disagree.
- **How to fix it:**
  1. Add a method on `Employee` and use it in both places.
- **Solution:**

  Before:
  ```java
  .filter(e -> e.getStatus() == EmployeeStatus.ACTIVE)
  ```
  After:
  ```java
  // Employee.java
  /** Only an active employee may hold a session. */
  public boolean canHoldSession() {
      return status == EmployeeStatus.ACTIVE;
  }

  // SessionService.java (both places)
  .filter(Employee::canHoldSession)
  ```

## Top Priorities
1. L-2 — an old refresh family survives a new sign-in in the same browser, and the user cannot end it.
2. L-1 — the CSRF cookie is the only security cookie without a prefix, so it can be overwritten from a sibling subdomain.
3. L-3 — handle this before the set-password flow ships, or some valid passwords will never sign in.
4. L-4 — fix this before running a second API instance.
