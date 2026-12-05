# Guide: Phase 0 Part 4b, passwords and the first Super Admin

Branch: `feature/auth-passwords` in `hotel-reservation/`. Part 4c (the frontend pages) uses the same branch name in `frontend/`. Merge this backend part first.

Code blocks that start with a file path are the full contents of that file, unless the step says "add" or "change".

## Goal

A new employee can set a password from an invitation link. An active employee can ask for a reset link and set a new password with it. One backend command creates the first Super Admin and sends their invitation.

Scope items: 21 (set password, forgot password), 57 (first Super Admin), and the link rules of 46. The invite and resend screens for managers stay in Phase 3.

## How it works

1. **Seed command.** You start the app once with `app.seed.super-admin-email` set. It creates a `PENDING` Super Admin with no password, saves a 48-hour invitation token, queues the invitation email, and stops. If you run it again while the account is still `PENDING`, it sends a new link. Otherwise it refuses.
2. **Forgot password.** `POST /api/v1/auth/forgot-password` with an email. If the email belongs to an `ACTIVE` account, the app saves a 10-minute reset token and queues the reset email. The answer is always `202`, so nobody can learn which emails have accounts.
3. **The link.** The email holds `/staff/set-password#token=...`. The part after `#` is never sent to any server, so the token stays out of server logs.
4. **Set password.** `POST /api/v1/auth/set-password` with the token and the new password. Only now is the token used up, never when the page opens. An invitation makes the account `ACTIVE`. A reset ends every session of that person.
5. **One live link.** A new link for the same person and purpose kills the old one, and stops the old email if it is still waiting (audit L-4).
6. **One error.** An expired, used or replaced link, or an account in the wrong state, gets `TOKEN_INVALID`.

## Concepts you need

**Token and its hash**: the token is a long random text in the link. The database stores only its SHA-256 hash, a fixed-length fingerprint that cannot be turned back into the token.
Why you need it: someone who reads the database still cannot use the links. `Tokens.newToken()` and `Tokens.sha256()` already exist from Part 3a.

**Row lock (`PESSIMISTIC_WRITE`)**: a `SELECT ... FOR UPDATE` that makes other transactions wait for this row until yours ends.
Why you need it: two reset requests for one person at the same moment would otherwise both create a live token, and the database allows only one.

**Lock order**: every method locks the employee row first, then its tokens.
Why you need it: if one request held the token and waited for the employee while another did the opposite, both would wait forever (a deadlock).

**Bulk update (`@Modifying @Query`)**: one `UPDATE` statement for many rows, without loading them.
Why you need it: revoking a person's old token or ending all their sessions is one statement.

**Custom validation annotation**: your own annotation, like `@NotBlank`, with a small class that does the check.
Why you need it: the password rule (8 to 64 characters, at most 72 bytes) is needed in more than one place, so it lives in `validation/`.

**Rate limit bucket**: a counter that allows a number of tries per time window. Bucket4j and Caffeine are already used for sign-in.
Why you need it: forgot password allows 3 requests per 15 minutes per email, and 5 per 15 minutes per IP (S08).

**`ApplicationRunner`**: a Spring bean whose `run` method is called once the app has started.
Why you need it: it is the "operations command" for the seed. It exists only when the seed setting is present.

## Before you start

1. Part 4a is merged into `main`.
2. Make sure Docker is running.
3. Check that `.env` has `APP_FRONTEND_URL=http://localhost:3000`, with no `/` at the end. After Step 1 the app refuses to start without it.
4. In `hotel-reservation/`, make sure `git status` is clean. Then run:

```powershell
git switch main
```

```powershell
git pull
```

```powershell
git switch -c feature/auth-passwords
```

You do not need a new library or a database migration.

## Steps

### Step 1: Add the settings

What to do: change five files.

Why: link lifetimes and request limits are S08 numbers, so they live in `application.yaml`, not in code. `app.frontend-url` builds the link in the email.

In `src/main/resources/application.yaml`, **replace** the `app.auth` block with this:

```yaml
    # S08: sign-in lock (5 failures in 15 minutes, locked 30 minutes) and rate limit (5 per 15 minutes per IP and email)
    auth:
        max-failed-sign-ins: 5
        failed-sign-in-window: 15m
        lock-duration: 30m
        sign-in-attempts-per-window: 5
        sign-in-attempt-window: 15m
        # S08: invitation link 48 hours, reset link 10 minutes
        invitation-link-ttl: 48h
        reset-link-ttl: 10m
        # S08: forgot password, 3 per 15 minutes per email and 5 per 15 minutes per IP
        forgot-password-per-email: 3
        forgot-password-per-ip: 5
        forgot-password-window: 15m
```

**Replace** `config/AppProperties.java` with this. It adds five values to `Auth`, the `frontendUrl` and `seed` values, and the `Seed` record:

```java
package com.esplenin.hotel_reservation.config;

import jakarta.validation.Valid;
import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotEmpty;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Pattern;
import jakarta.validation.constraints.Positive;
import jakarta.validation.constraints.Size;
import java.time.Duration;
import java.util.List;
import org.hibernate.validator.constraints.time.DurationMin;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.bind.DefaultValue;
import org.springframework.validation.annotation.Validated;

/**
 * Typed {@code app.*} settings. Only the keys in use are bound; the rest are
 * added when their feature lands.
 */
@Validated
@ConfigurationProperties("app")
public record AppProperties(
        @NotEmpty List<@Pattern(regexp = AppProperties.RESOLVED, message = "is not set") String> corsAllowedOrigins,
        @Valid @NotNull ClientIp clientIp,
        @Valid @NotNull Jwt jwt,
        @Valid @NotNull Cookie cookie,
        @Valid @NotNull Auth auth,
        @Valid @NotNull Mail mail,
        @NotNull @Pattern(regexp = "https?://\\S*[^/\\s]", message = "must be an http(s) address without a trailing /")
        String frontendUrl,
        @Valid Seed seed) {

    // An unset ${VARIABLE} binds as that literal text, which @NotBlank would accept.
    static final String RESOLVED = "(?s)(?!\\$\\{).*";

    public record ClientIp(
            @NotBlank String headerName,
            @NotBlank @Pattern(regexp = RESOLVED, message = "is not set") String sharedSecret) {
    }

    /** HS256 needs a key of at least 256 bits, so the secret has at least 32 characters. */
    public record Jwt(
            @NotBlank @Size(min = 32) @Pattern(regexp = RESOLVED, message = "is not set") String secret,
            @Positive int accessTtlMinutes,
            @Positive int refreshTtlDays) {
    }

    /** Auth cookies are always Secure and host-only; only SameSite is configurable. */
    public record Cookie(@NotNull @Pattern(regexp = "Strict|Lax") String sameSite) {
    }

    /** Sign-in limits, link lifetimes and forgot-password limits (S08 defaults in application.yaml). */
    public record Auth(
            @Positive int maxFailedSignIns,
            @NotNull Duration failedSignInWindow,
            @NotNull Duration lockDuration,
            @Positive int signInAttemptsPerWindow,
            @NotNull Duration signInAttemptWindow,
            @NotNull @DurationMin(minutes = 1) Duration invitationLinkTtl,
            @NotNull @DurationMin(minutes = 1) Duration resetLinkTtl,
            @Positive int forgotPasswordPerEmail,
            @Positive int forgotPasswordPerIp,
            @NotNull @DurationMin(seconds = 1) Duration forgotPasswordWindow) {
    }

    /** Sender and outbox timing. One try plus one per retry delay, so 4 delays mean 5 attempts. */
    public record Mail(
            @NotBlank @Email @Pattern(regexp = RESOLVED, message = "is not set") String fromAddress,
            @NotBlank @Pattern(regexp = RESOLVED, message = "is not set") String fromName,
            @NotEmpty List<@NotNull @DurationMin(seconds = 1) Duration> retryDelays,
            @Positive int batchSize,
            @NotNull @DurationMin(seconds = 1) Duration pollInterval,
            @NotNull @DurationMin(seconds = 1) Duration maxRunTime,
            @NotNull @DurationMin(seconds = 1) Duration claimTime) {
    }

    /** The first Super Admin, set only when the seed command runs. */
    public record Seed(
            @NotBlank @Email @Size(max = 254) String superAdminEmail,
            @NotBlank @Size(max = 150) @DefaultValue("Super Admin") String superAdminName) {
    }
}
```

`frontendUrl` must start with `http://` or `https://` and must not end with `/`. An unset `${APP_FRONTEND_URL}` fails that check too, so the app stops at startup instead of sending broken links.

`seed` has no `@NotNull`: it is empty unless you run the seed command. `@DefaultValue` gives the name "Super Admin" when you do not pass one.

In `src/test/resources/config/application.properties`, **add**:

```properties
APP_FRONTEND_URL=http://localhost:3000
```

Two test files build `AppProperties` by hand, so they need the new values or they will not compile.

In `AppPropertiesTests.java`, **change** the end of the `new AppProperties(...)` call to:

```java
                new AppProperties.Auth(5, Duration.ofMinutes(15), Duration.ofMinutes(30), 5, Duration.ofMinutes(15),
                        Duration.ofHours(48), Duration.ofMinutes(10), 3, 5, Duration.ofMinutes(15)),
                mail, "http://localhost:3000", null);
```

In `security/JwtServiceTests.java`, **change** the end of the `new AppProperties(...)` call to:

```java
                new AppProperties.Auth(5, Duration.ofMinutes(15), Duration.ofMinutes(30), 5, Duration.ofMinutes(15),
                        Duration.ofHours(48), Duration.ofMinutes(10), 3, 5, Duration.ofMinutes(15)),
                new AppProperties.Mail("hotel@example.test", "Esplenin", List.of(Duration.ofMinutes(1)), 20,
                        Duration.ofSeconds(30), Duration.ofSeconds(60), Duration.ofMinutes(5)),
                "http://localhost:3000", null);
```

### Step 2: Add the shared pieces

What to do: create one file and change two.

Why: the password rule, the new error code and the employee audit entry are used by Step 6, and later by Phase 3.

`src/main/java/com/esplenin/hotel_reservation/validation/StaffPassword.java`:

```java
package com.esplenin.hotel_reservation.validation;

import jakarta.validation.Constraint;
import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;
import jakarta.validation.Payload;
import java.lang.annotation.Documented;
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import java.nio.charset.StandardCharsets;

/**
 * A new staff password: 8 to 64 characters (S07) and at most 72 UTF-8 bytes, because BCrypt reads
 * only the first 72. Null is refused.
 */
@Documented
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = StaffPassword.Validator.class)
public @interface StaffPassword {

    int MIN_CHARACTERS = 8;
    int MAX_CHARACTERS = 64;
    int MAX_BYTES = 72;

    String message() default "must be 8 to 64 characters and at most 72 bytes";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};

    class Validator implements ConstraintValidator<StaffPassword, String> {

        @Override
        public boolean isValid(String value, ConstraintValidatorContext context) {
            if (value == null) {
                return false;
            }
            // Code points, so an emoji counts as one character, as a person would count it.
            int characters = value.codePointCount(0, value.length());
            return characters >= MIN_CHARACTERS && characters <= MAX_CHARACTERS
                    && value.getBytes(StandardCharsets.UTF_8).length <= MAX_BYTES;
        }
    }
}
```

It counts characters the way a person does, so an emoji is one character, not two. The 72-byte limit exists because BCrypt ignores everything after byte 72. With accented letters or other scripts, a password can be short enough and still too long in bytes.

In `exceptions/ErrorCode.java`, **change** the end of the list to:

```java
    TOO_MANY_REQUESTS,
    /** An invitation or reset link that is expired, used, replaced, or for an account in the wrong state. */
    TOKEN_INVALID;
```

**Replace** `audit/AuditService.java` with this. It adds `recordEmployee`, for actions an employee takes:

```java
package com.esplenin.hotel_reservation.audit;

import com.esplenin.hotel_reservation.audit.models.entity.AuditLog;
import com.esplenin.hotel_reservation.common.models.enums.ActorType;
import com.esplenin.hotel_reservation.common.models.enums.EmployeeRole;
import com.esplenin.hotel_reservation.config.RequestIdFilter;
import java.util.UUID;
import org.slf4j.MDC;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Propagation;
import org.springframework.transaction.annotation.Transactional;

/** Writes audit entries. Other features call this service, never the repository. */
@Service
public class AuditService {

    private final AuditLogRepository repository;

    AuditService(AuditLogRepository repository) {
        this.repository = repository;
    }

    /**
     * An action the system took on its own, written in the caller's transaction so it commits or
     * rolls back with the change it records.
     */
    @Transactional(propagation = Propagation.MANDATORY)
    public void recordSystem(String action, String entityType, UUID entityId, UUID branchId) {
        repository.save(new AuditLog(ActorType.SYSTEM, null, null, branchId, action, entityType, entityId,
                null, null, null, MDC.get(RequestIdFilter.MDC_KEY)));
    }

    /** An action an employee took, written in the caller's transaction. */
    @Transactional(propagation = Propagation.MANDATORY)
    public void recordEmployee(UUID actorId, EmployeeRole actorRole, UUID branchId, String action,
            String entityType, UUID entityId) {
        repository.save(new AuditLog(ActorType.EMPLOYEE, actorId, actorRole, branchId, action, entityType,
                entityId, null, null, null, MDC.get(RequestIdFilter.MDC_KEY)));
    }
}
```

### Step 3: Stop an old link's waiting email

What to do: change two files in `notifications/`.

Why: this is audit finding L-4. If a person asks for a second link, the first email may still be waiting to be sent. Its link is already dead, so it would only confuse them. Both changes happen in the same transaction as the new link.

**Replace** `notifications/EmailOutboxRepository.java` with this:

```java
package com.esplenin.hotel_reservation.notifications;

import com.esplenin.hotel_reservation.notifications.models.entity.EmailOutbox;
import com.esplenin.hotel_reservation.notifications.models.enums.EmailStatus;
import jakarta.persistence.LockModeType;
import jakarta.persistence.QueryHint;
import java.time.Instant;
import java.util.List;
import java.util.UUID;
import org.springframework.data.domain.Limit;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.QueryHints;

interface EmailOutboxRepository extends JpaRepository<EmailOutbox, UUID> {

    /** FOR UPDATE SKIP LOCKED (-2): a row another instance is sending is passed over, not waited for. */
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @QueryHints(@QueryHint(name = "jakarta.persistence.lock.timeout", value = "-2"))
    List<EmailOutbox> findByStatusAndNextAttemptAtLessThanEqualOrderByNextAttemptAt(
            EmailStatus status, Instant now, Limit limit);

    /** Waits for a send job that is claiming the row, then reads it fresh. */
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    List<EmailOutbox> findByRecipientEmployeeIdAndTemplateKeyAndStatus(UUID recipientEmployeeId,
            String templateKey, EmailStatus status);
}
```

The lock makes the method wait if the send job is claiming the row at that moment, then read it fresh.

**Replace** `notifications/EmailOutboxService.java` with this:

```java
package com.esplenin.hotel_reservation.notifications;

import com.esplenin.hotel_reservation.notifications.models.entity.EmailOutbox;
import com.esplenin.hotel_reservation.notifications.models.enums.EmailStatus;
import java.time.Clock;
import java.time.Instant;
import java.util.HashMap;
import java.util.Locale;
import java.util.Map;
import java.util.UUID;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Propagation;
import org.springframework.transaction.annotation.Transactional;

/** Queues emails. Other features call this service, never the repository. */
@Service
public class EmailOutboxService {

    static final String LINK_EXPIRES_AT = "linkExpiresAt";

    private final EmailOutboxRepository outbox;
    private final Clock clock;

    EmailOutboxService(EmailOutboxRepository outbox, Clock clock) {
        this.outbox = outbox;
        this.clock = clock;
    }

    /**
     * Saved in the caller's transaction, so the email exists only if the change it is about does.
     *
     * @param linkExpiresAt when the secret link in {@code params} stops working
     */
    @Transactional(propagation = Propagation.MANDATORY)
    public void queueSecretLink(EmailTemplate template, String recipientEmail, UUID employeeId, String locale,
            Map<String, Object> params, Instant linkExpiresAt) {
        if (!params.keySet().containsAll(template.requiredParams())) {
            throw new IllegalArgumentException(template + " needs " + template.requiredParams());
        }
        Map<String, Object> stored = new HashMap<>(params);
        stored.put(LINK_EXPIRES_AT, linkExpiresAt.toString());
        outbox.save(new EmailOutbox(recipientEmail.toLowerCase(Locale.ROOT), employeeId, template.name(), locale,
                stored, "EMPLOYEE", employeeId, null, clock.instant()));
    }

    /**
     * Stops this employee's waiting emails of this template, because a newer link replaced theirs.
     * An email the job is sending at this moment can still arrive; its link no longer works.
     */
    @Transactional(propagation = Propagation.MANDATORY)
    public void cancelWaiting(EmailTemplate template, UUID employeeId) {
        outbox.findByRecipientEmployeeIdAndTemplateKeyAndStatus(employeeId, template.name(), EmailStatus.PENDING)
                .forEach(email -> {
                    email.setStatus(EmailStatus.FAILED);
                    email.setLastError("Replaced by a newer link");
                    email.setParams(Map.of());
                });
    }
}
```

### Step 4: Store tokens and end sessions

What to do: create one repository and change three files in `auth/`.

Why: the password code needs to find a token, revoke the old one, lock the employee by email, and end all of a person's sessions.

`src/main/java/com/esplenin/hotel_reservation/auth/VerificationTokenRepository.java`:

```java
package com.esplenin.hotel_reservation.auth;

import com.esplenin.hotel_reservation.auth.models.entity.VerificationToken;
import com.esplenin.hotel_reservation.auth.models.enums.VerificationPurpose;
import jakarta.persistence.LockModeType;
import java.time.Instant;
import java.util.Optional;
import java.util.UUID;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;

interface VerificationTokenRepository extends JpaRepository<VerificationToken, UUID> {

    /** No lock and no entity, so the caller can lock the employee row first. */
    @Query("select t.employeeId from VerificationToken t where t.tokenHash = :tokenHash")
    Optional<UUID> findEmployeeIdByTokenHash(String tokenHash);

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    Optional<VerificationToken> findByTokenHash(String tokenHash);

    /** Kills the live token of this purpose, so a new one can be issued (one live token per purpose). */
    @Modifying
    @Query("""
            update VerificationToken t set t.revokedAt = :now
            where t.employeeId = :employeeId and t.purpose = :purpose
              and t.consumedAt is null and t.revokedAt is null
            """)
    int revokeLive(UUID employeeId, VerificationPurpose purpose, Instant now);
}
```

`findEmployeeIdByTokenHash` returns only the id, with no lock and no entity. That lets the caller lock the employee row before the token row, to keep the lock order.

**Replace** `auth/EmployeeRepository.java` with this. It adds `findByEmailForUpdate`:

```java
package com.esplenin.hotel_reservation.auth;

import com.esplenin.hotel_reservation.auth.models.entity.Employee;
import jakarta.persistence.LockModeType;
import java.util.Optional;
import java.util.UUID;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;

public interface EmployeeRepository extends JpaRepository<Employee, UUID> {

    /** lower() on the column matches the {@code employees_email_lower_key} index. */
    @Query("select e from Employee e where lower(e.email) = lower(:email)")
    Optional<Employee> findByEmail(String email);

    /** Locks the row, so link requests for one employee run one after another. */
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select e from Employee e where lower(e.email) = lower(:email)")
    Optional<Employee> findByEmailForUpdate(String email);

    /** Locks the row so concurrent sign-in results are counted one after another. */
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select e from Employee e where e.id = :id")
    Optional<Employee> findByIdForUpdate(UUID id);
}
```

**Replace** `auth/RefreshTokenRepository.java` with this. It adds `revokeAllForEmployee`:

```java
package com.esplenin.hotel_reservation.auth;

import com.esplenin.hotel_reservation.auth.models.entity.RefreshToken;
import jakarta.persistence.LockModeType;
import java.time.Instant;
import java.util.Optional;
import java.util.UUID;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;

public interface RefreshTokenRepository extends JpaRepository<RefreshToken, UUID> {

    /** Locks the row so two refreshes with the same token are handled one after another. */
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    Optional<RefreshToken> findByTokenHash(String tokenHash);

    /** True while the family has a token that is neither rotated nor revoked. */
    @Query("""
            select count(t) > 0 from RefreshToken t
            where t.familyId = :familyId and t.replacedById is null and t.revokedAt is null and t.expiresAt > :now
            """)
    boolean isFamilyActive(UUID familyId, Instant now);

    @Modifying
    @Query("update RefreshToken t set t.revokedAt = :now where t.familyId = :familyId and t.revokedAt is null")
    int revokeFamily(UUID familyId, Instant now);

    @Modifying
    @Query("update RefreshToken t set t.revokedAt = :now where t.employeeId = :employeeId and t.revokedAt is null")
    int revokeAllForEmployee(UUID employeeId, Instant now);
}
```

In `auth/SessionService.java`, **add** this import:

```java
import org.springframework.transaction.annotation.Propagation;
```

Then **add** this method just above `employee(UUID employeeId)`:

```java
    /** Ends every session of this employee in the caller's transaction (password reset). */
    @Transactional(propagation = Propagation.MANDATORY)
    void endAll(UUID employeeId) {
        refreshTokens.revokeAllForEmployee(employeeId, clock.instant());
    }
```

`authenticate` already checks on every request that the session family is still active. So once every refresh token is revoked, the old access cookie stops working at once.

### Step 5: Add the forgot-password limit

What to do: create two files and replace one in `auth/`.

Why: forgot password needs two limits, one per email and one per IP. The bucket code from sign-in moves into `RateLimitBuckets`, so both limiters share it instead of copying it.

`src/main/java/com/esplenin/hotel_reservation/auth/RateLimitBuckets.java`:

```java
package com.esplenin.hotel_reservation.auth;

import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;
import io.github.bucket4j.Bandwidth;
import io.github.bucket4j.Bucket;
import io.github.bucket4j.ConsumptionProbe;
import io.github.bucket4j.TimeMeter;
import java.time.Clock;
import java.time.Duration;

/**
 * One Bucket4j bucket per key, refilled in full once per window. Counts live in this instance only
 * and reset on restart.
 */
final class RateLimitBuckets {

    private static final long MAX_KEYS = 100_000;

    private final Cache<String, Bucket> buckets;
    private final Bandwidth limit;
    private final TimeMeter timeMeter;

    RateLimitBuckets(int capacity, Duration window, Clock clock) {
        this.limit = Bandwidth.builder()
                .capacity(capacity)
                .refillIntervally(capacity, window)
                .build();
        // Bounded and expiring, so many different keys cannot grow memory without limit.
        this.buckets = Caffeine.newBuilder()
                .maximumSize(MAX_KEYS)
                .expireAfterAccess(window)
                .build();
        // The injected clock lets tests move time.
        this.timeMeter = new TimeMeter() {
            @Override
            public long currentTimeNanos() {
                return clock.millis() * 1_000_000;
            }

            @Override
            public boolean isWallClockBased() {
                return true;
            }
        };
    }

    /** Takes one attempt. Returns {@link Duration#ZERO} when allowed, otherwise how long to wait. */
    Duration take(String key) {
        Bucket bucket = buckets.get(key, k -> Bucket.builder()
                .addLimit(limit)
                .withCustomTimePrecision(timeMeter)
                .build());
        ConsumptionProbe probe = bucket.tryConsumeAndReturnRemaining(1);
        return probe.isConsumed() ? Duration.ZERO : Duration.ofNanos(probe.getNanosToWaitForRefill());
    }
}
```

**Replace** `auth/InMemorySignInRateLimiter.java` with this. It behaves as before, using the shared class:

```java
package com.esplenin.hotel_reservation.auth;

import com.esplenin.hotel_reservation.config.AppProperties;
import java.time.Clock;
import java.time.Duration;
import org.springframework.stereotype.Component;

/**
 * One bucket per IP and email, refilled in full once per window. shortcut: per instance, move to
 * Redis before running more than one API instance.
 */
@Component
class InMemorySignInRateLimiter implements SignInRateLimiter {

    private final RateLimitBuckets buckets;

    InMemorySignInRateLimiter(AppProperties properties, Clock clock) {
        var auth = properties.auth();
        this.buckets = new RateLimitBuckets(auth.signInAttemptsPerWindow(), auth.signInAttemptWindow(), clock);
    }

    @Override
    public Duration tryAcquire(String ipAddress, String email) {
        return buckets.take(ipAddress + '|' + email);
    }
}
```

`src/main/java/com/esplenin/hotel_reservation/auth/ForgotPasswordRateLimiter.java`:

```java
package com.esplenin.hotel_reservation.auth;

import com.esplenin.hotel_reservation.config.AppProperties;
import java.time.Clock;
import java.time.Duration;
import org.springframework.stereotype.Component;

/**
 * Forgot-password requests: one limit per email and a separate one per IP (S08). shortcut: per
 * instance, like sign-in; move to Redis before running more than one API instance.
 */
@Component
class ForgotPasswordRateLimiter {

    private final RateLimitBuckets byEmail;
    private final RateLimitBuckets byIp;

    ForgotPasswordRateLimiter(AppProperties properties, Clock clock) {
        var auth = properties.auth();
        this.byEmail = new RateLimitBuckets(auth.forgotPasswordPerEmail(), auth.forgotPasswordWindow(), clock);
        this.byIp = new RateLimitBuckets(auth.forgotPasswordPerIp(), auth.forgotPasswordWindow(), clock);
    }

    /** {@link Duration#ZERO} when allowed, otherwise how long to wait. */
    Duration tryAcquire(String ipAddress, String email) {
        Duration wait = byEmail.take(email);
        return wait.isZero() ? byIp.take(ipAddress) : wait;
    }
}
```

The email is checked first. A request that the email limit refuses does not use up one of the IP's 5 tries.

### Step 6: Write the password rules

What to do: create `auth/PasswordService.java`.

Why: this class holds every rule from "How it works". Four details matter:

- **The password is hashed before the transaction.** BCrypt takes about a quarter of a second on purpose. Doing it first keeps row locks short. It also runs for a wrong token, so a wrong token answers as slowly as a right one.
- **Every method locks the employee row first.** See "Lock order" above.
- **`sendLink` revokes, cancels and issues in one transaction.** The database allows one live token per person and purpose, so the old one must be revoked before the new one is saved.
- **The class is public** so the tests, which sit in the base package, can call `inviteFirstSuperAdmin`. Its other methods are package-private.

```java
package com.esplenin.hotel_reservation.auth;

import com.esplenin.hotel_reservation.audit.AuditService;
import com.esplenin.hotel_reservation.auth.models.entity.Employee;
import com.esplenin.hotel_reservation.auth.models.entity.VerificationToken;
import com.esplenin.hotel_reservation.auth.models.enums.EmployeeStatus;
import com.esplenin.hotel_reservation.auth.models.enums.VerificationPurpose;
import com.esplenin.hotel_reservation.common.models.enums.EmployeeRole;
import com.esplenin.hotel_reservation.config.AppProperties;
import com.esplenin.hotel_reservation.exceptions.ApiException;
import com.esplenin.hotel_reservation.exceptions.ErrorCode;
import com.esplenin.hotel_reservation.exceptions.RateLimitedException;
import com.esplenin.hotel_reservation.notifications.EmailOutboxService;
import com.esplenin.hotel_reservation.notifications.EmailTemplate;
import com.esplenin.hotel_reservation.security.Tokens;
import java.time.Clock;
import java.time.Duration;
import java.time.Instant;
import java.util.Locale;
import java.util.Map;
import java.util.UUID;
import org.springframework.http.HttpStatus;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;
import org.springframework.transaction.support.TransactionTemplate;

/**
 * Invitation and password-reset links (schema "Employee invitations and password reset"). Every
 * method locks the employee row before its tokens, so two requests never wait on each other.
 */
@Service
public class PasswordService {

    private static final String SET_PASSWORD_PATH = "/staff/set-password#token=";

    private final EmployeeRepository employees;
    private final VerificationTokenRepository tokens;
    private final SessionService sessions;
    private final EmailOutboxService emails;
    private final AuditService audit;
    private final ForgotPasswordRateLimiter rateLimiter;
    private final PasswordEncoder passwordEncoder;
    private final TransactionTemplate transactions;
    private final AppProperties.Auth limits;
    private final String frontendUrl;
    private final Clock clock;

    PasswordService(EmployeeRepository employees, VerificationTokenRepository tokens, SessionService sessions,
            EmailOutboxService emails, AuditService audit, ForgotPasswordRateLimiter rateLimiter,
            PasswordEncoder passwordEncoder, TransactionTemplate transactions, AppProperties properties,
            Clock clock) {
        this.employees = employees;
        this.tokens = tokens;
        this.sessions = sessions;
        this.emails = emails;
        this.audit = audit;
        this.rateLimiter = rateLimiter;
        this.passwordEncoder = passwordEncoder;
        this.transactions = transactions;
        this.limits = properties.auth();
        this.frontendUrl = properties.frontendUrl();
        this.clock = clock;
    }

    /**
     * Creates the first Super Admin as Pending, or finds it again, and queues its invitation. Refused
     * for any other account, so the command can never take over a real one.
     */
    public UUID inviteFirstSuperAdmin(String rawEmail, String fullName) {
        String email = rawEmail.trim().toLowerCase(Locale.ROOT);
        return transactions.execute(status -> {
            Employee employee = employees.findByEmailForUpdate(email)
                    .orElseGet(() -> employees.save(new Employee(EmployeeRole.SUPER_ADMIN, null, fullName.trim(),
                            email, EmployeeStatus.PENDING)));
            if (employee.getRole() != EmployeeRole.SUPER_ADMIN || employee.getStatus() != EmployeeStatus.PENDING) {
                throw new IllegalStateException("Refused: this email belongs to an account that is not a Pending"
                        + " Super Admin.");
            }
            sendLink(employee, VerificationPurpose.INVITE);
            audit.recordSystem("EMPLOYEE_INVITED", "EMPLOYEE", employee.getId(), null);
            return employee.getId();
        });
    }

    /** Same answer for every email, so the response never shows whether an account exists. */
    void requestReset(String rawEmail, String ipAddress) {
        String email = rawEmail.trim().toLowerCase(Locale.ROOT);
        Duration wait = rateLimiter.tryAcquire(ipAddress, email);
        if (!wait.isZero()) {
            throw new RateLimitedException(wait);
        }
        transactions.executeWithoutResult(status -> employees.findByEmailForUpdate(email)
                .filter(employee -> employee.getStatus() == EmployeeStatus.ACTIVE)
                .ifPresent(employee -> sendLink(employee, VerificationPurpose.PASSWORD_RESET)));
    }

    /** The link is used up here, when the password is submitted, never when the page opens. */
    void setPassword(String rawToken, String password) {
        // Hashed before any lock is taken: BCrypt is slow on purpose.
        String passwordHash = passwordEncoder.encode(password);
        String tokenHash = Tokens.sha256(rawToken);
        transactions.executeWithoutResult(status -> {
            Employee employee = tokens.findEmployeeIdByTokenHash(tokenHash)
                    .flatMap(employees::findByIdForUpdate)
                    .orElseThrow(PasswordService::tokenInvalid);
            VerificationToken token = tokens.findByTokenHash(tokenHash).orElseThrow(PasswordService::tokenInvalid);
            boolean invite = token.getPurpose() == VerificationPurpose.INVITE;
            EmployeeStatus needed = invite ? EmployeeStatus.PENDING : EmployeeStatus.ACTIVE;
            Instant now = clock.instant();
            if (token.getConsumedAt() != null || token.getRevokedAt() != null
                    || !now.isBefore(token.getExpiresAt()) || employee.getStatus() != needed) {
                throw tokenInvalid();
            }
            token.setConsumedAt(now);
            employee.setPasswordHash(passwordHash);
            if (invite) {
                employee.setStatus(EmployeeStatus.ACTIVE);
            } else {
                // Every session ends. The sign-in lock and failure count stay: only time ends a lock.
                sessions.endAll(employee.getId());
            }
            audit.recordEmployee(employee.getId(), employee.getRole(), employee.getBranchId(),
                    invite ? "INVITATION_ACCEPTED" : "PASSWORD_RESET_COMPLETED", "EMPLOYEE", employee.getId());
        });
    }

    /**
     * Replaces the employee's live link for this purpose and queues the email. The old link and its
     * waiting email stop in the same transaction. The caller holds the employee row lock.
     */
    private void sendLink(Employee employee, VerificationPurpose purpose) {
        boolean invite = purpose == VerificationPurpose.INVITE;
        Duration ttl = invite ? limits.invitationLinkTtl() : limits.resetLinkTtl();
        EmailTemplate template = invite ? EmailTemplate.EMPLOYEE_INVITATION : EmailTemplate.PASSWORD_RESET;
        Instant now = clock.instant();
        Instant expiresAt = now.plus(ttl);

        tokens.revokeLive(employee.getId(), purpose, now);
        emails.cancelWaiting(template, employee.getId());
        String rawToken = Tokens.newToken();
        tokens.save(new VerificationToken(employee.getId(), purpose, Tokens.sha256(rawToken), expiresAt));

        String link = frontendUrl + SET_PASSWORD_PATH + rawToken;
        Map<String, Object> params = invite
                ? Map.of("name", employee.getFullName(), "link", link, "hours", ttl.toHours())
                : Map.of("name", employee.getFullName(), "link", link, "minutes", ttl.toMinutes());
        emails.queueSecretLink(template, employee.getEmail(), employee.getId(), employee.getPreferredLocale(),
                params, expiresAt);
    }

    /** One answer for expired, used and revoked links, and for an account in the wrong state. */
    private static ApiException tokenInvalid() {
        return new ApiException(ErrorCode.TOKEN_INVALID, HttpStatus.BAD_REQUEST,
                "This link has expired or was already used. Ask for a new one.");
    }
}
```

`inviteFirstSuperAdmin` refuses a `PENDING` account with another role too. Otherwise the command could send a Super Admin invitation to a receptionist's address.

### Step 7: Add the endpoints and the seed command

What to do: create three files and change three.

Why: the controller only reads the request and calls the service. The seed command only reads its setting, calls the service and stops the app.

`src/main/java/com/esplenin/hotel_reservation/auth/dto/ForgotPasswordRequest.java`:

```java
package com.esplenin.hotel_reservation.auth.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

/** The answer is the same for every address, known or not. */
public record ForgotPasswordRequest(@NotBlank @Email @Size(max = 254) String email) {

    @Override
    public String toString() {
        return "ForgotPasswordRequest[email=***]";
    }
}
```

`@Email` here closes the rest of audit finding L-7. The sign-in email stays unchecked on purpose (Part 3a): a badly typed address there gets the same answer as a wrong password.

`src/main/java/com/esplenin/hotel_reservation/auth/dto/SetPasswordRequest.java`:

```java
package com.esplenin.hotel_reservation.auth.dto;

import com.esplenin.hotel_reservation.validation.StaffPassword;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

/** One request for invitations and resets: the token says which. */
public record SetPasswordRequest(
        @NotBlank @Size(max = 64) String token,
        @StaffPassword String password) {

    /** Keeps the token and the password out of logs and error output. */
    @Override
    public String toString() {
        return "SetPasswordRequest[token=***, password=***]";
    }
}
```

**Replace** `auth/dto/SignInRequest.java` with this. Sign-in now uses the same password rule (Part 4 plan). A password that could never be set gets `400 VALIDATION_FAILED` before any account is looked up, so it reveals nothing and does not count toward the lock:

```java
package com.esplenin.hotel_reservation.auth.dto;

import com.esplenin.hotel_reservation.validation.StaffPassword;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

/**
 * The email is not checked as an email format: a wrong address gets the same answer as a wrong
 * password. The password follows the same rule as a new one, so a password that could never be
 * set gets 400 at once (Part 4 plan).
 */
public record SignInRequest(
        @NotBlank @Size(max = 254) String email,
        @StaffPassword String password) {

    /** Keeps the password out of logs and error output. */
    @Override
    public String toString() {
        return "SignInRequest[email=***, password=***]";
    }
}
```

**Replace** `auth/AuthController.java` with this. It adds `forgotPassword` and `setPassword`:

```java
package com.esplenin.hotel_reservation.auth;

import com.esplenin.hotel_reservation.auth.dto.EmployeeResponse;
import com.esplenin.hotel_reservation.auth.dto.ForgotPasswordRequest;
import com.esplenin.hotel_reservation.auth.dto.SetPasswordRequest;
import com.esplenin.hotel_reservation.auth.dto.SignInRequest;
import com.esplenin.hotel_reservation.auth.mapper.EmployeeMapper;
import com.esplenin.hotel_reservation.security.StaffPrincipal;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import jakarta.validation.Valid;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.security.web.csrf.CsrfToken;
import org.springframework.security.web.csrf.CsrfTokenRepository;
import org.springframework.web.bind.annotation.CookieValue;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

/** Staff sign-in and sessions. Every POST here needs the CSRF header, sign-in included. */
@RestController
@RequestMapping("/api/v1/auth")
class AuthController {

    private final SignInService signIn;
    private final SessionService sessions;
    private final PasswordService passwords;
    private final AuthCookies cookies;
    private final CsrfTokenRepository csrfTokens;
    private final EmployeeMapper mapper;

    AuthController(SignInService signIn, SessionService sessions, PasswordService passwords, AuthCookies cookies,
            CsrfTokenRepository csrfTokens, EmployeeMapper mapper) {
        this.signIn = signIn;
        this.sessions = sessions;
        this.passwords = passwords;
        this.cookies = cookies;
        this.csrfTokens = csrfTokens;
        this.mapper = mapper;
    }

    /** Sets the CSRF cookie, so the sign-in page can send the header on its first POST. */
    @GetMapping("/csrf")
    ResponseEntity<Void> csrf(CsrfToken token) {
        token.getToken(); // loading the deferred token writes the cookie
        return ResponseEntity.noContent().build();
    }

    @PostMapping("/sign-in")
    EmployeeResponse signIn(@Valid @RequestBody SignInRequest body,
            @CookieValue(name = AuthCookies.REFRESH, required = false) String previousRefreshToken,
            @AuthenticationPrincipal StaffPrincipal previous, HttpServletRequest request,
            HttpServletResponse response) {
        // NGINX decides which client-IP header to trust; Tomcat then reports that address here (Part 5).
        SignInService.SignedIn signedIn = signIn.signIn(body.email(), body.password(), request.getRemoteAddr());
        // A session this browser already had ends, so it cannot outlive the new one (shared front-desk PCs).
        sessions.signOut(previousRefreshToken, previous == null ? null : previous.sessionFamilyId());
        cookies.write(response, signedIn.session(), sessions.accessTtl());
        // A new CSRF token after sign-in, so a token seen before sign-in stops working.
        csrfTokens.saveToken(csrfTokens.generateToken(request), request, response);
        return mapper.toResponse(signedIn.employee());
    }

    @PostMapping("/session/refresh")
    ResponseEntity<Void> refresh(@CookieValue(name = AuthCookies.REFRESH, required = false) String refreshToken,
            HttpServletResponse response) {
        cookies.write(response, sessions.refresh(refreshToken), sessions.accessTtl());
        return ResponseEntity.noContent().build();
    }

    @PostMapping("/session/sign-out")
    ResponseEntity<Void> signOut(@CookieValue(name = AuthCookies.REFRESH, required = false) String refreshToken,
            @AuthenticationPrincipal StaffPrincipal principal, HttpServletResponse response) {
        sessions.signOut(refreshToken, principal == null ? null : principal.sessionFamilyId());
        cookies.clear(response);
        return ResponseEntity.noContent().build();
    }

    /** 202 for every email: the reset link, if any, is sent by the email job. */
    @PostMapping("/forgot-password")
    ResponseEntity<Void> forgotPassword(@Valid @RequestBody ForgotPasswordRequest body, HttpServletRequest request) {
        passwords.requestReset(body.email(), request.getRemoteAddr());
        return ResponseEntity.accepted().build();
    }

    /** For invitations and resets. No sign-in follows: the person signs in with the new password. */
    @PostMapping("/set-password")
    ResponseEntity<Void> setPassword(@Valid @RequestBody SetPasswordRequest body) {
        passwords.setPassword(body.token(), body.password());
        return ResponseEntity.noContent().build();
    }

    @GetMapping("/me")
    @PreAuthorize("isAuthenticated()")
    EmployeeResponse me(@AuthenticationPrincipal StaffPrincipal principal) {
        return mapper.toResponse(sessions.employee(principal.employeeId()));
    }
}
```

In `security/SecurityConfig.java`, **change** the `permitAll()` line for the auth POSTs to:

```java
                        .requestMatchers(HttpMethod.POST, "/api/v1/auth/sign-in",
                                "/api/v1/auth/session/refresh", "/api/v1/auth/session/sign-out",
                                "/api/v1/auth/forgot-password", "/api/v1/auth/set-password").permitAll()
```

Both endpoints are open to signed-out people, but they still need the CSRF header like every other POST.

`src/main/java/com/esplenin/hotel_reservation/auth/SuperAdminSeed.java`:

```java
package com.esplenin.hotel_reservation.auth;

import com.esplenin.hotel_reservation.config.AppProperties;
import java.util.UUID;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.context.ConfigurableApplicationContext;
import org.springframework.stereotype.Component;

/**
 * The operations command for the first Super Admin. It exists only when
 * {@code app.seed.super-admin-email} is set: it queues the invitation, then stops the app.
 */
@Component
@ConditionalOnProperty("app.seed.super-admin-email")
class SuperAdminSeed implements ApplicationRunner {

    private static final Logger log = LoggerFactory.getLogger(SuperAdminSeed.class);

    private final PasswordService passwords;
    private final AppProperties.Seed seed;
    private final ConfigurableApplicationContext context;

    SuperAdminSeed(PasswordService passwords, AppProperties properties, ConfigurableApplicationContext context) {
        this.passwords = passwords;
        this.seed = properties.seed();
        this.context = context;
    }

    @Override
    public void run(ApplicationArguments args) {
        UUID id = passwords.inviteFirstSuperAdmin(seed.superAdminEmail(), seed.superAdminName());
        log.info("Super Admin invitation queued, employee_id={}", id);
        // A one-off command: stop instead of serving requests. A running app sends the email.
        System.exit(SpringApplication.exit(context));
    }
}
```

`@ConditionalOnProperty` means the bean does not exist in a normal start, so it can never run by accident. `System.exit` stops the app after the seed. The email is then sent by whichever copy of the app is running, within 30 seconds.

### Step 8: Add the tests

What to do: create two files in `src/test/java/com/esplenin/hotel_reservation/`.

Why: they prove each rule from "How it works". `MutableClock` moves time, so the 48-hour and 10-minute limits are tested to the second. The tests read the link from the waiting email row, the same place the real email gets it.

`StaffPasswordTests.java`:

```java
package com.esplenin.hotel_reservation;

import static org.assertj.core.api.Assertions.assertThat;

import com.esplenin.hotel_reservation.validation.StaffPassword;
import jakarta.validation.Validation;
import org.junit.jupiter.api.Test;

/** TC-021-08 and the BCrypt byte limit (audit 01, L-3). */
class StaffPasswordTests {

    private record Form(@StaffPassword String password) {
    }

    private static boolean valid(String password) {
        try (var factory = Validation.buildDefaultValidatorFactory()) {
            return factory.getValidator().validate(new Form(password)).isEmpty();
        }
    }

    @Test
    void tc021_08_eightToSixtyFourCharactersAreAccepted() {
        assertThat(valid("a".repeat(8))).isTrue();
        assertThat(valid("a".repeat(64))).isTrue();
        assertThat(valid("a".repeat(7))).isFalse();
        assertThat(valid("a".repeat(65))).isFalse();
        assertThat(valid(null)).isFalse();
    }

    @Test
    void moreThanSeventyTwoBytesIsRefusedEvenWhenShortEnough() {
        // "é" is 2 bytes: 36 of them are 72 bytes, 37 are 74.
        assertThat(valid("é".repeat(36))).isTrue();
        assertThat(valid("é".repeat(37))).isFalse();
    }

    @Test
    void anEmojiCountsAsOneCharacter() {
        // Each of these is 2 Java chars and 4 bytes: 8 of them are 8 characters and 32 bytes.
        assertThat(valid("😀".repeat(8))).isTrue();
        assertThat(valid("😀".repeat(7))).isFalse();
    }
}
```

`PasswordFlowTests.java`:

```java
package com.esplenin.hotel_reservation;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestPostProcessors.csrf;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.header;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

import com.esplenin.hotel_reservation.auth.PasswordService;
import com.esplenin.hotel_reservation.auth.models.entity.Employee;
import com.esplenin.hotel_reservation.auth.models.enums.EmployeeStatus;
import com.esplenin.hotel_reservation.branches.models.entity.Branch;
import com.esplenin.hotel_reservation.common.models.enums.EmployeeRole;
import jakarta.persistence.EntityManager;
import jakarta.servlet.http.Cookie;
import java.time.Duration;
import java.util.List;
import java.util.Locale;
import java.util.UUID;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.system.CapturedOutput;
import org.springframework.boot.test.system.OutputCaptureExtension;
import org.springframework.boot.webmvc.test.autoconfigure.AutoConfigureMockMvc;
import org.springframework.context.annotation.Import;
import org.springframework.http.HttpHeaders;
import org.springframework.http.MediaType;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.mock.web.MockHttpServletRequest;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.test.web.servlet.ResultActions;
import org.springframework.transaction.support.TransactionTemplate;

/**
 * Phase 0 Part 4b: invitations, password reset and the first Super Admin, through the real filter
 * chain and database. Same Spring context as {@link AuthFlowTests}; every test uses its own
 * employees and IP, so rate-limit buckets never mix.
 */
@Import({TestcontainersConfiguration.class, MutableClockConfiguration.class})
@SpringBootTest(properties = "app.cookie.same-site=Strict")
@AutoConfigureMockMvc
@ExtendWith(OutputCaptureExtension.class)
class PasswordFlowTests {

    private static final String OLD_PASSWORD = "correct-horse-battery";
    private static final String NEW_PASSWORD = "new-staple-password";
    private static String oldPasswordHash;

    @Autowired
    MockMvc mvc;
    @Autowired
    MutableClock clock;
    @Autowired
    PasswordService passwords;
    @Autowired
    PasswordEncoder passwordEncoder;
    @Autowired
    TransactionTemplate transactions;
    @Autowired
    EntityManager entityManager;
    @Autowired
    JdbcTemplate jdbc;

    private String ip;

    @BeforeEach
    void setUp() {
        clock.set(MutableClockConfiguration.START);
        if (oldPasswordHash == null) {
            oldPasswordHash = passwordEncoder.encode(OLD_PASSWORD);
        }
        fromNewIp();
    }

    // --- First Super Admin (seed command) ---

    @Test
    void tc057_02_seedCreatesAPendingSuperAdminAndQueuesTheInvitation() {
        String email = newEmail();

        UUID id = passwords.inviteFirstSuperAdmin("  " + email.toUpperCase(Locale.ROOT) + " ", "Ana Cruz");

        assertThat(jdbc.queryForMap("select role, branch_id, status, password_hash, email from employees where id = ?",
                id)).containsEntry("role", "SUPER_ADMIN").containsEntry("branch_id", null)
                .containsEntry("status", "PENDING").containsEntry("password_hash", null).containsEntry("email", email);
        assertThat(waitingLink(id, "EMPLOYEE_INVITATION")).startsWith("http://localhost:3000/staff/set-password#token=");
        assertThat(jdbc.queryForObject("select params ->> 'hours' from email_outbox where recipient_employee_id = ?",
                String.class, id)).isEqualTo("48");
        assertThat(jdbc.queryForObject("select count(*) from audit_logs where action = 'EMPLOYEE_INVITED'"
                + " and entity_id = ? and actor_type = 'SYSTEM'", Integer.class, id)).isEqualTo(1);
    }

    @Test
    void tc046_04_runningTheSeedAgainReplacesTheLinkAndItsWaitingEmail() throws Exception {
        String email = newEmail();
        UUID id = passwords.inviteFirstSuperAdmin(email, "Super Admin");
        String oldToken = token(waitingLink(id, "EMPLOYEE_INVITATION"));

        assertThat(passwords.inviteFirstSuperAdmin(email, "Super Admin")).isEqualTo(id);

        // Audit L-4: the old email will not be sent, and its link is gone from the database.
        assertThat(jdbc.queryForList("select status, last_error, params::text as params from email_outbox"
                + " where recipient_employee_id = ? and status = 'FAILED'", id))
                .singleElement()
                .satisfies(row -> assertThat(row).containsEntry("last_error", "Replaced by a newer link")
                        .containsEntry("params", "{}"));
        setPassword(oldToken, NEW_PASSWORD).andExpect(jsonPath("$.code").value("TOKEN_INVALID"));
        setPassword(token(waitingLink(id, "EMPLOYEE_INVITATION")), NEW_PASSWORD).andExpect(status().isNoContent());
    }

    @Test
    void seedIsRefusedOnceTheAccountIsActive() throws Exception {
        String email = newEmail();
        UUID id = passwords.inviteFirstSuperAdmin(email, "Super Admin");
        setPassword(token(waitingLink(id, "EMPLOYEE_INVITATION")), NEW_PASSWORD).andExpect(status().isNoContent());

        assertThatThrownBy(() -> passwords.inviteFirstSuperAdmin(email, "Super Admin"))
                .isInstanceOf(IllegalStateException.class);
        assertThat(jdbc.queryForObject("select count(*) from verification_tokens where employee_id = ?",
                Integer.class, id)).isEqualTo(1);
    }

    @Test
    void seedIsRefusedForAnotherRoleEvenWhilePending() {
        Employee receptionist = employee(EmployeeRole.RECEPTIONIST, EmployeeStatus.PENDING);

        assertThatThrownBy(() -> passwords.inviteFirstSuperAdmin(receptionist.getEmail(), "Super Admin"))
                .isInstanceOf(IllegalStateException.class);
        assertThat(jdbc.queryForObject("select count(*) from email_outbox where recipient_employee_id = ?",
                Integer.class, receptionist.getId())).isZero();
    }

    // --- Set password from an invitation ---

    @Test
    void tc046_02_onlySubmittingAGoodPasswordUsesUpTheLink() throws Exception {
        UUID id = passwords.inviteFirstSuperAdmin(newEmail(), "Super Admin");
        String token = token(waitingLink(id, "EMPLOYEE_INVITATION"));

        // A refused password leaves the link alive.
        setPassword(token, "short").andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.code").value("VALIDATION_FAILED"));
        assertThat(jdbc.queryForObject("select consumed_at is null from verification_tokens where employee_id = ?",
                Boolean.class, id)).isTrue();

        setPassword(token, NEW_PASSWORD).andExpect(status().isNoContent());

        assertThat(jdbc.queryForObject("select status from employees where id = ?", String.class, id))
                .isEqualTo("ACTIVE");
        assertThat(jdbc.queryForObject("select count(*) from audit_logs where action = 'INVITATION_ACCEPTED'"
                + " and entity_id = ? and actor_type = 'EMPLOYEE' and actor_id = ? and actor_role = 'SUPER_ADMIN'",
                Integer.class, id, id)).isEqualTo(1);
        // Used: the same link is refused, and the new password signs in.
        setPassword(token, "another-password").andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.code").value("TOKEN_INVALID"));
        signIn(emailOf(id), NEW_PASSWORD).andExpect(status().isOk());
    }

    @Test
    void tc046_03_invitationLinkWorksForFortyEightHoursOnly() throws Exception {
        UUID late = passwords.inviteFirstSuperAdmin(newEmail(), "Super Admin");
        UUID onTime = passwords.inviteFirstSuperAdmin(newEmail(), "Super Admin");

        clock.set(MutableClockConfiguration.START.plus(Duration.ofHours(48)).minusSeconds(1));
        setPassword(token(waitingLink(onTime, "EMPLOYEE_INVITATION")), NEW_PASSWORD).andExpect(status().isNoContent());
        clock.set(MutableClockConfiguration.START.plus(Duration.ofHours(48)));
        setPassword(token(waitingLink(late, "EMPLOYEE_INVITATION")), NEW_PASSWORD)
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.code").value("TOKEN_INVALID"));
    }

    @Test
    void invitationIsRefusedOnceTheAccountIsNoLongerPending() throws Exception {
        UUID id = passwords.inviteFirstSuperAdmin(newEmail(), "Super Admin");
        jdbc.update("update employees set status = 'DEACTIVATED' where id = ?", id);

        setPassword(token(waitingLink(id, "EMPLOYEE_INVITATION")), NEW_PASSWORD)
                .andExpect(jsonPath("$.code").value("TOKEN_INVALID"));
    }

    @Test
    void unknownTokenGetsTheSameError() throws Exception {
        setPassword("not-a-real-token", NEW_PASSWORD).andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.code").value("TOKEN_INVALID"));
    }

    // --- Forgot password and reset ---

    @Test
    void knownAndUnknownEmailsGetTheSameAnswer() throws Exception {
        Employee active = employee(EmployeeRole.RECEPTIONIST, EmployeeStatus.ACTIVE);

        String known = forgot(active.getEmail()).andExpect(status().isAccepted())
                .andReturn().getResponse().getContentAsString();
        fromNewIp();
        String unknown = forgot(newEmail()).andExpect(status().isAccepted())
                .andReturn().getResponse().getContentAsString();

        assertThat(known).isEqualTo(unknown).isEmpty();
        assertThat(waitingLink(active.getId(), "PASSWORD_RESET")).contains("#token=");
        assertThat(jdbc.queryForObject("select params ->> 'minutes' from email_outbox where recipient_employee_id = ?",
                String.class, active.getId())).isEqualTo("10");
    }

    @Test
    void onlyAnActiveAccountGetsAResetLink() throws Exception {
        for (EmployeeStatus status : List.of(EmployeeStatus.PENDING, EmployeeStatus.SUSPENDED,
                EmployeeStatus.DEACTIVATED)) {
            Employee e = employee(EmployeeRole.RECEPTIONIST, status);
            forgot(e.getEmail()).andExpect(status().isAccepted());
            assertThat(jdbc.queryForObject("select count(*) from verification_tokens where employee_id = ?",
                    Integer.class, e.getId())).as(status.name()).isZero();
        }
    }

    @Test
    void tc021_09_resetLinkWorksForTenMinutesOnly() throws Exception {
        Employee late = employee(EmployeeRole.RECEPTIONIST, EmployeeStatus.ACTIVE);
        Employee onTime = employee(EmployeeRole.RECEPTIONIST, EmployeeStatus.ACTIVE);
        forgot(late.getEmail());
        forgot(onTime.getEmail());

        clock.set(MutableClockConfiguration.START.plus(Duration.ofMinutes(10)).minusSeconds(1));
        setPassword(token(waitingLink(onTime.getId(), "PASSWORD_RESET")), NEW_PASSWORD)
                .andExpect(status().isNoContent());
        clock.set(MutableClockConfiguration.START.plus(Duration.ofMinutes(10)));
        setPassword(token(waitingLink(late.getId(), "PASSWORD_RESET")), NEW_PASSWORD)
                .andExpect(jsonPath("$.code").value("TOKEN_INVALID"));
    }

    @Test
    void aNewResetRequestReplacesTheOldLink() throws Exception {
        Employee e = employee(EmployeeRole.RECEPTIONIST, EmployeeStatus.ACTIVE);
        forgot(e.getEmail());
        String oldToken = token(waitingLink(e.getId(), "PASSWORD_RESET"));
        forgot(e.getEmail());

        setPassword(oldToken, NEW_PASSWORD).andExpect(jsonPath("$.code").value("TOKEN_INVALID"));
        setPassword(token(waitingLink(e.getId(), "PASSWORD_RESET")), NEW_PASSWORD).andExpect(status().isNoContent());
    }

    @Test
    void resetEndsEverySessionAndWritesTheAudit() throws Exception {
        Employee e = employee(EmployeeRole.SUPERVISOR, EmployeeStatus.ACTIVE);
        String access = cookieValue(signIn(e.getEmail(), OLD_PASSWORD).andExpect(status().isOk()), "__Host-access");
        mvc.perform(get("/api/v1/auth/me").cookie(new Cookie("__Host-access", access))).andExpect(status().isOk());

        forgot(e.getEmail());
        setPassword(token(waitingLink(e.getId(), "PASSWORD_RESET")), NEW_PASSWORD).andExpect(status().isNoContent());

        mvc.perform(get("/api/v1/auth/me").cookie(new Cookie("__Host-access", access)))
                .andExpect(status().isUnauthorized());
        assertThat(jdbc.queryForObject("select count(*) from audit_logs where action = 'PASSWORD_RESET_COMPLETED'"
                + " and actor_id = ? and actor_role = 'SUPERVISOR' and branch_id = ?",
                Integer.class, e.getId(), e.getBranchId())).isEqualTo(1);
        fromNewIp();
        signIn(e.getEmail(), OLD_PASSWORD).andExpect(jsonPath("$.code").value("INVALID_CREDENTIALS"));
        fromNewIp();
        signIn(e.getEmail(), NEW_PASSWORD).andExpect(status().isOk());
    }

    @Test
    void tc021_03_aResetDoesNotClearTheLock() throws Exception {
        Employee e = employee(EmployeeRole.RECEPTIONIST, EmployeeStatus.ACTIVE);
        for (int i = 0; i < 5; i++) {
            fromNewIp();
            signIn(e.getEmail(), "wrong-password");
        }
        forgot(e.getEmail());
        setPassword(token(waitingLink(e.getId(), "PASSWORD_RESET")), NEW_PASSWORD).andExpect(status().isNoContent());

        fromNewIp();
        signIn(e.getEmail(), NEW_PASSWORD).andExpect(jsonPath("$.code").value("INVALID_CREDENTIALS"));
        clock.set(MutableClockConfiguration.START.plus(Duration.ofMinutes(30)));
        fromNewIp();
        signIn(e.getEmail(), NEW_PASSWORD).andExpect(status().isOk());
    }

    @Test
    void resetIsRefusedOnceTheAccountIsSuspended() throws Exception {
        Employee e = employee(EmployeeRole.RECEPTIONIST, EmployeeStatus.ACTIVE);
        forgot(e.getEmail());
        jdbc.update("update employees set status = 'SUSPENDED' where id = ?", e.getId());

        setPassword(token(waitingLink(e.getId(), "PASSWORD_RESET")), NEW_PASSWORD)
                .andExpect(jsonPath("$.code").value("TOKEN_INVALID"));
    }

    @Test
    void fourthRequestForOneEmailIsRateLimited() throws Exception {
        String email = newEmail();
        for (int i = 0; i < 3; i++) {
            fromNewIp();
            forgot(email).andExpect(status().isAccepted());
        }
        fromNewIp();
        forgot(email).andExpect(status().isTooManyRequests())
                .andExpect(jsonPath("$.code").value("TOO_MANY_REQUESTS"))
                .andExpect(header().exists(HttpHeaders.RETRY_AFTER));

        clock.set(MutableClockConfiguration.START.plus(Duration.ofMinutes(15)));
        forgot(email).andExpect(status().isAccepted());
    }

    @Test
    void sixthRequestFromOneIpIsRateLimited() throws Exception {
        for (int i = 0; i < 5; i++) {
            forgot(newEmail()).andExpect(status().isAccepted());
        }
        forgot(newEmail()).andExpect(status().isTooManyRequests());
    }

    @Test
    void forgotPasswordNeedsAnEmailAddress() throws Exception {
        forgot("g:a@example.test,b@example.test;").andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.code").value("VALIDATION_FAILED"));
    }

    @Test
    void bothEndpointsNeedTheCsrfToken() throws Exception {
        mvc.perform(post("/api/v1/auth/forgot-password").contentType(MediaType.APPLICATION_JSON)
                .content("{\"email\":\"" + newEmail() + "\"}")).andExpect(status().isForbidden());
        mvc.perform(post("/api/v1/auth/set-password").contentType(MediaType.APPLICATION_JSON)
                .content(setPasswordBody("x", NEW_PASSWORD))).andExpect(status().isForbidden());
    }

    @Test
    void logsNeverHoldTheTokenOrThePassword(CapturedOutput output) throws Exception {
        Employee e = employee(EmployeeRole.RECEPTIONIST, EmployeeStatus.ACTIVE);
        forgot(e.getEmail());
        String token = token(waitingLink(e.getId(), "PASSWORD_RESET"));
        setPassword(token, NEW_PASSWORD).andExpect(status().isNoContent());
        setPassword(token, NEW_PASSWORD).andExpect(status().isBadRequest());

        assertThat(output.getAll()).doesNotContain(token, NEW_PASSWORD);
    }

    @Test
    void signInUsesTheSamePasswordRule() throws Exception {
        Employee e = employee(EmployeeRole.RECEPTIONIST, EmployeeStatus.ACTIVE);
        for (String password : List.of("a".repeat(7), "a".repeat(65), "é".repeat(37))) {
            signIn(e.getEmail(), password).andExpect(status().isBadRequest())
                    .andExpect(jsonPath("$.code").value("VALIDATION_FAILED"));
        }
        // Refused before the service runs, so none of them counts toward the lock.
        assertThat(jdbc.queryForObject("select failed_login_count from employees where id = ?", Integer.class,
                e.getId())).isZero();
    }

    // --- Helpers ---

    private Employee employee(EmployeeRole role, EmployeeStatus status) {
        return transactions.execute(tx -> {
            String code = TestEntities.randomLetters(10);
            Branch branch = TestEntities.branch(code, "Password Test " + code);
            entityManager.persist(branch);
            Employee employee = new Employee(role, branch.getId(), "Test Person", newEmail(), status);
            if (status != EmployeeStatus.PENDING) {
                employee.setPasswordHash(oldPasswordHash);
            }
            entityManager.persist(employee);
            return employee;
        });
    }

    private static String newEmail() {
        return TestEntities.randomLetters(12).toLowerCase(Locale.ROOT) + "@example.test";
    }

    private String emailOf(UUID id) {
        return jdbc.queryForObject("select email from employees where id = ?", String.class, id);
    }

    /** The link in the employee's one waiting email of this template. */
    private String waitingLink(UUID employeeId, String template) {
        return jdbc.queryForObject("select params ->> 'link' from email_outbox where recipient_employee_id = ?"
                + " and template_key = ? and status = 'PENDING'", String.class, employeeId, template);
    }

    private static String token(String link) {
        return link.substring(link.indexOf("#token=") + "#token=".length());
    }

    private void fromNewIp() {
        ip = "10.2." + (int) (Math.random() * 250) + "." + (int) (Math.random() * 250);
    }

    private MockHttpServletRequest remoteIp(MockHttpServletRequest request) {
        request.setRemoteAddr(ip);
        return request;
    }

    private static String setPasswordBody(String token, String password) {
        return "{\"token\":\"" + token + "\",\"password\":\"" + password + "\"}";
    }

    private ResultActions setPassword(String token, String password) throws Exception {
        return mvc.perform(post("/api/v1/auth/set-password").with(csrf())
                .contentType(MediaType.APPLICATION_JSON)
                .content(setPasswordBody(token, password)));
    }

    private ResultActions forgot(String email) throws Exception {
        return mvc.perform(post("/api/v1/auth/forgot-password").with(csrf()).with(this::remoteIp)
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"email\":\"" + email + "\"}"));
    }

    private ResultActions signIn(String email, String password) throws Exception {
        return mvc.perform(post("/api/v1/auth/sign-in").with(csrf()).with(this::remoteIp)
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"email\":\"" + email + "\",\"password\":\"" + password + "\"}"));
    }

    private static String cookieValue(ResultActions result, String name) {
        String header = result.andReturn().getResponse().getHeaders(HttpHeaders.SET_COOKIE).stream()
                .filter(h -> h.startsWith(name + "="))
                .findFirst()
                .orElseThrow(() -> new AssertionError("No Set-Cookie for " + name));
        return header.substring(name.length() + 1, header.indexOf(';'));
    }
}
```

`PasswordFlowTests` uses the same settings as `AuthFlowTests`, so both share one Spring context and one set of containers.

## Common mistakes

- **Using the token when the page opens.** A mail scanner opens links before the person does and would use it up. Only `POST /set-password` uses it.
- **Putting the token in the query string (`?token=`).** That part reaches Vercel and NGINX logs. Keep it after `#`.
- **Saving the new token before revoking the old one.** The database refuses a second live token for the same person and purpose.
- **Locking the token row before the employee row.** Two requests can then wait for each other forever.
- **Hashing the password inside the transaction.** It holds the row locks for a quarter of a second longer than needed.
- **Telling the caller whether the email exists.** Forgot password always answers `202` with no body.
- **Clearing the sign-in lock on reset.** The schema says only time ends a lock (TC-021-03).
- **Leaving `app.seed.super-admin-email` in a server's settings.** The command stops the app on every start. Pass it only on the command line.
- **Logging the request body.** It holds the token and the password. Both DTOs hide them in `toString`.

## How to check it works

**1. Run only the new tests** (Docker must be running):

```powershell
.\mvnw.cmd test "-Dtest=PasswordFlowTests,StaffPasswordTests"
```

Expect: 24 tests run, 0 failures.

**2. Run everything:**

```powershell
.\mvnw.cmd verify
```

Expect: 184 tests, `BUILD SUCCESS`.

**3. Create the first Super Admin (TC-057-02).** Start the local services:

```powershell
docker compose up -d
```

Run the seed command with your own address in place of `you@example.test`. `--server.port=0` picks any free port, so it works even while the app is running:

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--app.seed.super-admin-email=you@example.test --server.port=0"
```

Expect: the line `Super Admin invitation queued, employee_id=...`, then the command ends by itself. To give a name, add `--app.seed.super-admin-name=Ana` inside the quotes.

**4. Receive the invitation.** Start the app and leave it running:

```powershell
.\mvnw.cmd spring-boot:run
```

Wait 30 seconds, then open http://localhost:8025 (Mailpit). Expect: one email, "Set up your Esplenin staff account". Copy the part of its link after `#token=`.

**5. Set the password.** The frontend page comes in Part 4c, so for now call the API from a second PowerShell window. Paste your token in the first line, then run the whole block:

```powershell
$token = 'PASTE-THE-TOKEN-HERE'
$api = 'http://localhost:8081/api/v1/auth'
$csrf = [regex]::Match((Invoke-WebRequest -UseBasicParsing "$api/csrf").Headers['Set-Cookie'], '__Host-XSRF-TOKEN=([^;]+)').Groups[1].Value
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession
$session.Cookies.Add((New-Object System.Net.Cookie('__Host-XSRF-TOKEN', $csrf, '/', 'localhost')))
$body = @{ token = $token; password = 'choose-a-password' } | ConvertTo-Json
(Invoke-WebRequest -UseBasicParsing -Method Post "$api/set-password" -WebSession $session -Headers @{ 'X-XSRF-TOKEN' = $csrf } -ContentType 'application/json' -Body $body).StatusCode
```

Expect: `204`. The cookie is added by hand because Windows PowerShell does not send a `Secure` cookie over `http://`. Browsers treat `localhost` as safe, so the real page does not need this.

Run the last line again. Expect: an error with status 400. The link is used up.

**6. Sign in** in the same window:

```powershell
(Invoke-WebRequest -UseBasicParsing -Method Post "$api/sign-in" -WebSession $session -Headers @{ 'X-XSRF-TOKEN' = $csrf } -ContentType 'application/json' -Body (@{ email = 'you@example.test'; password = 'choose-a-password' } | ConvertTo-Json)).Content
```

Expect: your employee as JSON, with `"role":"SUPER_ADMIN"` and `"branchId":null`. You can also sign in at http://localhost:3000/staff/login.

**7. Run the seed command again** (step 3). Expect: it fails with `Refused: this email belongs to an account that is not a Pending Super Admin.`

**8. Ask for a reset:**

```powershell
(Invoke-WebRequest -UseBasicParsing -Method Post "$api/forgot-password" -WebSession $session -Headers @{ 'X-XSRF-TOKEN' = $csrf } -ContentType 'application/json' -Body (@{ email = 'you@example.test' } | ConvertTo-Json)).StatusCode
```

Expect: `202`, and after 30 seconds a "Reset your Esplenin password" email in Mailpit. An unknown address also gets `202` and no email.

## Known limits

- **Response time can hint that an account exists.** Forgot password does a little more database work for a known active email. The answer is the same, but the time can differ by a few milliseconds.
- **The forgot-password counts live in memory**, like sign-in. They reset when the app restarts and are not shared between copies of the app. They move to Redis before a second copy runs.
- **An old email can still arrive** if the job is sending it at the exact moment a new link is made. Its link no longer works.
- **A locked account can reset its password** and still cannot sign in until the lock ends (TC-021-03). Part 4c's page text should say so.
- **Part 4c must count characters the same way:** in TypeScript, `[...value].length`, not `value.length`.
- **Old tokens are not deleted yet.** The daily cleanup job from S10 comes later.

## After you finish

1. Update `context/progress-tracker.md`: what was built and the test results. Close open questions L-4 and L-7.
2. In `context/test-cases.md`, mark as `PASSING`: TC-021-03, TC-021-08, TC-021-09, TC-046-02, TC-046-03 and TC-046-04, with the test class names. Mark TC-057-02 `PASSING` once you have done check 3.
3. In `context/architecture.md`, add `POST /api/v1/auth/forgot-password` and `POST /api/v1/auth/set-password` to the endpoint list.
4. Commit message: `feat(auth): add password links and first Super Admin seed`

## Next

`/test`, then `/review`. After 4b is merged: `/guide phase 0 part 4c`.
