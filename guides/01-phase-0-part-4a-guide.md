# Guide: Phase 0 Part 4a, email outbox

Branch: `feature/email-outbox` in `hotel-reservation/`. Do this before Part 4b.

Code blocks that start with a file path are the full contents of that file, unless the step says "add" or "change".

**Updated 2026-12-03** with the fixes from `reports/08-email-outbox-part-4a-audit.md`.

## Goal

Any feature can queue an email. A background job sends it within about 30 seconds, tries again if sending fails, and never sends a link that has already expired.

Part 4b will use this to send invitation and password reset links. Nothing in the app queues an email yet, so in this part you test it with the tests and one row added by hand.

## How it works

1. A feature saves an email as a row in the `email_outbox` table.
2. Every 30 seconds, a job looks for rows that are due.
3. If the link in the email has expired, the row becomes `FAILED` and nothing is sent.
4. Otherwise the job first saves that it is making a try. Then it sends the email, with no database transaction open. Then it saves the result.
5. If sending works, the row becomes `SENT`. If it fails, the job waits 1 minute, then 10 minutes, then 1 hour, then 24 hours. After the 5th failed try, the row becomes `FAILED`.
6. Once a row is `SENT` or `FAILED`, its `params` are emptied, so the secret link is not kept.
7. If the app crashes while sending, the email is tried again after 5 minutes. The try still counts.

## Concepts you need

**Outbox**: a table of emails waiting to be sent.
Why you need it: the email is saved together with the change it is about. If the app crashes, neither is lost. A slow mail server also never slows down a request.

**Transaction**: a group of database changes that are all saved, or none are.
Why you need it: if creating an employee fails, the invitation email must disappear too.

**Scheduled job**: a method Spring runs again and again on a timer.
Why you need it: something has to check the outbox.

**ShedLock**: a library that lets only one copy of the app run a job at a time. It uses the `shedlock` table, which V1 already created.
Why you need it: two copies of the app must not both do the same work.

**`FOR UPDATE SKIP LOCKED`**: a database instruction that means "lock this row for me, and pass over rows somebody else has locked".
Why you need it: two copies of the app can never take the same row at the same moment.

**Thymeleaf template**: an HTML file with gaps that are filled in later. Values put in with `th:text` are made safe automatically.
Why you need it: a name such as `<b>Ana</b>` must show as text, not change the email.

**Message file**: a `.properties` file that holds the words, found by key.
Why you need it: other languages can be added later without touching the templates.

## Before you start

1. Make sure Docker is running.
2. Check that `.env` has `MAIL_FROM_ADDRESS` and `MAIL_FROM_NAME`. After Step 1 the app refuses to start without them.
3. In `hotel-reservation/`, make sure `git status` is clean. Then run:

```powershell
git switch main
```

```powershell
git pull
```

```powershell
git switch -c feature/email-outbox
```

You do not need a new library or a database migration.

## Steps

### Step 1: Add the settings

What to do: change five files and add one.

Why: the retry times and batch size must not be buried in code. The mail timeouts matter because, without them, a mail server that stops answering would block the job forever.

In `src/main/resources/application.yaml`, make four changes.

**Replace** the `hikari` block. Without the new setting, a refused row prints an email address in the logs:

```yaml
        hikari:
            maximum-pool-size: ${SPRING_DATASOURCE_HIKARI_MAXIMUM_POOL_SIZE:10}
            data-source-properties:
                # Error details list row values, such as emails and links
                logServerErrorDetail: false
```

**Replace** the `spring.mail` block. It adds the timeouts and the `messages` block:

```yaml
    mail:
        host: ${SPRING_MAIL_HOST:localhost}
        port: ${SPRING_MAIL_PORT:1025}
        username: ${SPRING_MAIL_USERNAME:}
        password: ${SPRING_MAIL_PASSWORD:}
        properties:
            # Without these, a mail server that stops answering blocks the job forever
            "[mail.smtp.connectiontimeout]": 5000
            # Longer: a server may check an email before it answers, and giving up early sends it twice
            "[mail.smtp.timeout]": 30000
            "[mail.smtp.writetimeout]": 5000

    messages:
        basename: i18n/email
        fallback-to-system-locale: false
```

**Replace** the `app.mail` block:

```yaml
    mail:
        from-address: ${MAIL_FROM_ADDRESS}
        from-name: ${MAIL_FROM_NAME}
        # Email outbox: 5 attempts, checked every 30 seconds (S10)
        retry-delays: 1m, 10m, 1h, 24h
        batch-size: 20
        poll-interval: 30s
        # No new email is started after this long, so a run ends before its lock does
        max-run-time: 60s
        # An email whose send never finished (a crash) is tried again after this long
        claim-time: 5m
    # Off in tests, so no job runs behind a test's back
    scheduling:
        enabled: true
```

**Replace** the `mail` block in the `staging | prod` part. `required` makes the app refuse to send without encryption:

```yaml
    mail:
        properties:
            "[mail.smtp.auth]": true
            "[mail.smtp.starttls.enable]": true
            "[mail.smtp.starttls.required]": true
```

In `config/AppProperties.java`, **add** `mail` as the last record parameter, after `auth`:

```java
        @Valid @NotNull Auth auth,
        @Valid @NotNull Mail mail) {
```

Then **add** this record at the end of the same class. It needs two new imports, `jakarta.validation.constraints.Email` and `org.hibernate.validator.constraints.time.DurationMin`:

```java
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
```

In `src/test/resources/config/application.properties`, **add**:

```properties
MAIL_FROM_ADDRESS=hotel@example.test
MAIL_FROM_NAME=Esplenin
app.scheduling.enabled=false
```

Two test files build `AppProperties` by hand, so they need the new value or they will not compile.

In `security/JwtServiceTests.java`, **change** the end of the `new AppProperties(...)` call to:

```java
                new AppProperties.Auth(5, Duration.ofMinutes(15), Duration.ofMinutes(30), 5, Duration.ofMinutes(15)),
                new AppProperties.Mail("hotel@example.test", "Esplenin", List.of(Duration.ofMinutes(1)), 20,
                        Duration.ofSeconds(30), Duration.ofSeconds(60), Duration.ofMinutes(5)));
```

`AppPropertiesTests.java` becomes:

```java
package com.esplenin.hotel_reservation;

import static org.assertj.core.api.Assertions.assertThat;

import com.esplenin.hotel_reservation.config.AppProperties;
import jakarta.validation.Validation;
import java.time.Duration;
import java.util.List;
import org.junit.jupiter.api.Test;

/** The binder leaves an unset variable as literal text; validation must refuse it. */
class AppPropertiesTests {

    private static final String GOOD_JWT_SECRET = "0123456789abcdef0123456789abcdef";

    private static final Duration SECOND = Duration.ofSeconds(1);

    private static int violations(String origin, String clientIpSecret, String jwtSecret, String sameSite) {
        return violations(origin, clientIpSecret, jwtSecret, sameSite, mail("hotel@example.test", SECOND, SECOND));
    }

    private static int mailViolations(AppProperties.Mail mail) {
        return violations("http://localhost:3000", "x", GOOD_JWT_SECRET, "Strict", mail);
    }

    private static AppProperties.Mail mail(String fromAddress, Duration retryDelay, Duration pollInterval) {
        return new AppProperties.Mail(fromAddress, "Esplenin", List.of(retryDelay), 20, pollInterval, SECOND, SECOND);
    }

    private static int violations(String origin, String clientIpSecret, String jwtSecret, String sameSite,
            AppProperties.Mail mail) {
        var properties = new AppProperties(List.of(origin),
                new AppProperties.ClientIp("X-Client-IP", clientIpSecret),
                new AppProperties.Jwt(jwtSecret, 15, 7),
                new AppProperties.Cookie(sameSite),
                new AppProperties.Auth(5, Duration.ofMinutes(15), Duration.ofMinutes(30), 5, Duration.ofMinutes(15)),
                mail);
        try (var factory = Validation.buildDefaultValidatorFactory()) {
            return factory.getValidator().validate(properties).size();
        }
    }

    @Test
    void unresolvedPlaceholdersAreRefused() {
        assertThat(violations("${APP_CORS_ALLOWED_ORIGINS}", "${CLIENT_IP_SHARED_SECRET}",
                "${JWT_SECRET_THAT_IS_LONGER_THAN_32_CHARS}", "Strict")).isEqualTo(3);
    }

    @Test
    void realValuesAreAccepted() {
        assertThat(violations("http://localhost:3000", "a$ecret{value}", GOOD_JWT_SECRET, "Strict")).isZero();
        assertThat(violations("http://localhost:3000", "a$ecret{value}", GOOD_JWT_SECRET, "Lax")).isZero();
    }

    @Test
    void shortJwtSecretIsRefused() {
        assertThat(violations("http://localhost:3000", "x", "too-short", "Strict")).isEqualTo(1);
    }

    @Test
    void wrongMailSettingsAreRefused() {
        assertThat(mailViolations(mail("hotel@example.test", SECOND, SECOND))).isZero();
        assertThat(mailViolations(mail("not an address", SECOND, SECOND))).isEqualTo(1);
        assertThat(mailViolations(mail("hotel@example.test", Duration.ZERO, SECOND))).isEqualTo(1);
        assertThat(mailViolations(mail("hotel@example.test", Duration.ofMinutes(-1), SECOND))).isEqualTo(1);
        assertThat(mailViolations(mail("hotel@example.test", SECOND, Duration.ZERO))).isEqualTo(1);
        // An unset variable arrives as this text, which is also not an address.
        assertThat(mailViolations(mail("${MAIL_FROM_ADDRESS}", SECOND, SECOND))).isEqualTo(2);
    }

    @Test
    void sameSiteNoneIsRefused() {
        assertThat(violations("http://localhost:3000", "x", GOOD_JWT_SECRET, "None")).isEqualTo(1);
    }
}
```

Add a small French file for the tests only, `src/test/resources/i18n/email_fr.properties`:

```properties
# Test only: proves the row's language is used. The real French texts come with the translations.
email.lang=fr
email.reset.subject=TEST-FR sujet
email.reset.body=TEST-FR corps
```

`app.frontend-url` is not added here. Part 4b uses it first, so it is added there.

### Step 2: Let the app clear the secret

What to do: in `notifications/models/entity/EmailOutbox.java`, **change** the `params` field to this.

Why: today the field says `updatable = false`, which tells Hibernate never to save a change to it. The secret link would stay in the database.

```java
    /** Emptied once the email is finished with, so a secret link is not kept. */
    @Setter
    @JdbcTypeCode(SqlTypes.JSON)
    @Column(nullable = false)
    private Map<String, Object> params;
```

### Step 3: Queue an email

What to do: create three files in `notifications/`.

Why: other features may call only the service, so the repository is not public. `Propagation.MANDATORY` makes the method fail if the caller has no transaction. That stops anyone from queueing an email for a change that is later undone.

The `-2` in the repository is Hibernate's code for `SKIP LOCKED`.

`queueSecretLink` saves the link's expiry time inside `params`, because the table has no column for it. It also refuses an email that is missing a value its template needs.

`src/main/java/com/esplenin/hotel_reservation/notifications/EmailTemplate.java`:

```java
package com.esplenin.hotel_reservation.notifications;

import java.util.Set;

/** Emails the app can send. The name is stored in email_outbox.template_key. */
public enum EmailTemplate {
    EMPLOYEE_INVITATION("email/employee-invitation", "email.invitation.subject", Set.of("name", "link", "hours")),
    PASSWORD_RESET("email/password-reset", "email.reset.subject", Set.of("name", "link", "minutes"));

    private final String view;
    private final String subjectKey;
    private final Set<String> requiredParams;

    EmailTemplate(String view, String subjectKey, Set<String> requiredParams) {
        this.view = view;
        this.subjectKey = subjectKey;
        this.requiredParams = requiredParams;
    }

    String view() {
        return view;
    }

    String subjectKey() {
        return subjectKey;
    }

    Set<String> requiredParams() {
        return requiredParams;
    }
}
```

`src/main/java/com/esplenin/hotel_reservation/notifications/EmailOutboxRepository.java`:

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
}
```

`src/main/java/com/esplenin/hotel_reservation/notifications/EmailOutboxService.java`:

```java
package com.esplenin.hotel_reservation.notifications;

import com.esplenin.hotel_reservation.notifications.models.entity.EmailOutbox;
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
}
```

### Step 4: Write the two emails

What to do: create one message file and two templates in `src/main/resources/`.

Why: the templates hold the layout and the message file holds the words. The project document does not give the wording, so this wording is a suggestion. Change it freely.

`i18n/email.properties`:

```properties
email.lang=en
email.greeting=Hello {0},
email.invitation.subject=Set up your Esplenin staff account
email.invitation.body=You have been invited to the Esplenin staff portal. Choose a password to activate your account.
email.invitation.action=Set password
email.invitation.expiry=This link works once and expires in {0} hours.
email.reset.subject=Reset your Esplenin password
email.reset.body=We received a request to reset your password. If you did not ask for this, ignore this email.
email.reset.action=Reset password
email.reset.expiry=This link works once and expires in {0} minutes.
```

`templates/email/employee-invitation.html`:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org" th:lang="#{email.lang}">
<head><meta charset="UTF-8"><title th:text="#{email.invitation.subject}"></title></head>
<body>
<p th:text="#{email.greeting(${name})}"></p>
<p th:text="#{email.invitation.body}"></p>
<p><a th:href="${link}" th:text="#{email.invitation.action}"></a></p>
<p th:text="#{email.invitation.expiry(${hours})}"></p>
</body>
</html>
```

`templates/email/password-reset.html`:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org" th:lang="#{email.lang}">
<head><meta charset="UTF-8"><title th:text="#{email.reset.subject}"></title></head>
<body>
<p th:text="#{email.greeting(${name})}"></p>
<p th:text="#{email.reset.body}"></p>
<p><a th:href="${link}" th:text="#{email.reset.action}"></a></p>
<p th:text="#{email.reset.expiry(${minutes})}"></p>
</body>
</html>
```

### Step 5: Send one email

What to do: create `notifications/EmailSender.java`.

Why: this class only builds and sends. It knows nothing about retries, so each class has one job. `onePerson` stops one secret link from going to several people.

```java
package com.esplenin.hotel_reservation.notifications;

import com.esplenin.hotel_reservation.config.AppProperties;
import com.esplenin.hotel_reservation.notifications.models.entity.EmailOutbox;
import jakarta.mail.MessagingException;
import jakarta.mail.internet.AddressException;
import jakarta.mail.internet.InternetAddress;
import jakarta.mail.internet.MimeMessage;
import java.io.UnsupportedEncodingException;
import java.nio.charset.StandardCharsets;
import java.util.Locale;
import org.springframework.context.MessageSource;
import org.springframework.mail.javamail.JavaMailSender;
import org.springframework.mail.javamail.MimeMessageHelper;
import org.springframework.stereotype.Component;
import org.thymeleaf.ITemplateEngine;
import org.thymeleaf.context.Context;

/** Renders one email in its own language and hands it to the mail server. */
@Component
class EmailSender {

    private final JavaMailSender mailSender;
    private final ITemplateEngine templates;
    private final MessageSource messages;
    private final AppProperties.Mail settings;

    EmailSender(JavaMailSender mailSender, ITemplateEngine templates, MessageSource messages,
            AppProperties properties) {
        this.mailSender = mailSender;
        this.templates = templates;
        this.messages = messages;
        this.settings = properties.mail();
    }

    void send(EmailOutbox email) throws MessagingException, UnsupportedEncodingException {
        EmailTemplate template = EmailTemplate.valueOf(email.getTemplateKey());
        Locale locale = Locale.forLanguageTag(email.getLocale());
        String html = templates.process(template.view(), new Context(locale, email.getParams()));

        MimeMessage message = mailSender.createMimeMessage();
        MimeMessageHelper helper = new MimeMessageHelper(message, StandardCharsets.UTF_8.name());
        helper.setFrom(settings.fromAddress(), settings.fromName());
        helper.setTo(onePerson(email.getRecipientEmail()));
        helper.setSubject(messages.getMessage(template.subjectKey(), null, locale));
        helper.setText(html, true);
        mailSender.send(message);
    }

    /** A group address ("g:a@x.test,b@y.test;") would send one secret link to several people. */
    private static InternetAddress onePerson(String address) throws AddressException {
        InternetAddress parsed = new InternetAddress(address, true);
        if (parsed.isGroup()) {
            throw new AddressException("Group address");
        }
        return parsed;
    }
}
```

### Step 6: Decide what happens to each email

What to do: create `notifications/EmailOutboxProcessor.java`.

Why: this class holds the rules from "How it works". Five details matter:

- **The try is counted before sending.** If saving the result fails, the email cannot repeat forever.
- **No transaction is open while sending.** A slow mail server does not hold a database connection.
- **`claim-time` is 5 minutes.** That is longer than one send should take, so another copy of the app does not send the same email meanwhile.
- **Only error class names and the server's 3-digit code are saved.** A full error message can contain the address or the link.
- **The class is public** so the tests, which sit in the base package, can call it. Other features must not.

```java
package com.esplenin.hotel_reservation.notifications;

import com.esplenin.hotel_reservation.config.AppProperties;
import com.esplenin.hotel_reservation.notifications.models.entity.EmailOutbox;
import com.esplenin.hotel_reservation.notifications.models.enums.EmailStatus;
import java.time.Clock;
import java.time.Duration;
import java.time.Instant;
import java.util.List;
import java.util.Map;
import java.util.UUID;
import java.util.regex.Matcher;
import java.util.regex.Pattern;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.core.NestedExceptionUtils;
import org.springframework.data.domain.Limit;
import org.springframework.mail.MailSendException;
import org.springframework.stereotype.Component;
import org.springframework.transaction.support.TransactionTemplate;

/** Sends due emails: count the attempt, send, then save the result. One bad email never holds up another. */
@Component
public class EmailOutboxProcessor {

    private static final Logger log = LoggerFactory.getLogger(EmailOutboxProcessor.class);
    /** The 3-digit code a mail server's reply starts with, such as 550. */
    private static final Pattern SERVER_CODE = Pattern.compile("^\\d{3}\\b");

    private final EmailOutboxRepository outbox;
    private final EmailSender sender;
    private final TransactionTemplate transactions;
    private final AppProperties.Mail settings;
    private final Clock clock;

    EmailOutboxProcessor(EmailOutboxRepository outbox, EmailSender sender, TransactionTemplate transactions,
            AppProperties properties, Clock clock) {
        this.outbox = outbox;
        this.sender = sender;
        this.transactions = transactions;
        this.settings = properties.mail();
        this.clock = clock;
    }

    public void processDue() {
        Instant stopAt = clock.instant().plus(settings.maxRunTime());
        for (int handled = 0; handled < settings.batchSize() && clock.instant().isBefore(stopAt); handled++) {
            List<EmailOutbox> claimed = transactions.execute(status -> claimNext());
            if (claimed.isEmpty()) {
                return;
            }
            EmailOutbox email = claimed.getFirst();
            if (email.getStatus() == EmailStatus.PENDING) {
                send(email);
            }
        }
    }

    private List<EmailOutbox> claimNext() {
        Instant now = clock.instant();
        List<EmailOutbox> due = outbox.findByStatusAndNextAttemptAtLessThanEqualOrderByNextAttemptAt(
                EmailStatus.PENDING, now, Limit.of(1));
        due.forEach(email -> claim(email, now));
        return due;
    }

    /** Counts the attempt before sending, so a crash or a failed save can never repeat without end. */
    private void claim(EmailOutbox email, Instant now) {
        try {
            if (linkExpired(email, now)) {
                fail(email, "Link expired before the email was sent");
                return;
            }
        } catch (RuntimeException e) {
            fail(email, "Unreadable params: " + e.getClass().getSimpleName());
            return;
        }
        if (email.getAttempts() > settings.retryDelays().size()) {
            fail(email, "Interrupted on the last attempt");
            return;
        }
        email.setAttempts(email.getAttempts() + 1);
        // Longer than one send can take, so no other instance picks it up meanwhile.
        email.setNextAttemptAt(now.plus(settings.claimTime()));
    }

    /** No transaction is open here: the mail server may be slow. */
    private void send(EmailOutbox email) {
        String error = null;
        try {
            sender.send(email);
        } catch (Exception e) {
            error = describe(e);
        }
        String result = error;
        transactions.executeWithoutResult(status -> record(email.getId(), result));
    }

    private void record(UUID id, String error) {
        EmailOutbox email = outbox.findById(id).orElseThrow();
        List<Duration> delays = settings.retryDelays();
        if (error == null) {
            email.setStatus(EmailStatus.SENT);
            email.setSentAt(clock.instant());
            email.setLastError(null);
            email.setParams(Map.of());
        } else if (email.getAttempts() > delays.size()) {
            fail(email, error);
        } else {
            email.setLastError(error);
            email.setNextAttemptAt(clock.instant().plus(delays.get(email.getAttempts() - 1)));
            log.warn("Email {} ({}) failed on attempt {}: {}", email.getId(), email.getTemplateKey(),
                    email.getAttempts(), error);
        }
    }

    /** Class names and the server's code only: a message can hold the address or the link. */
    private static String describe(Exception e) {
        // Spring keeps the mail server's own error here, not in the cause.
        Throwable cause = e instanceof MailSendException m && m.getMessageExceptions().length > 0
                ? m.getMessageExceptions()[0] : e;
        Throwable root = NestedExceptionUtils.getMostSpecificCause(cause);
        Matcher code = SERVER_CODE.matcher(String.valueOf(root.getMessage()));
        return e.getClass().getSimpleName() + " / " + root.getClass().getSimpleName()
                + (code.find() ? " " + code.group() : "");
    }

    private static boolean linkExpired(EmailOutbox email, Instant now) {
        Object expiresAt = email.getParams().get(EmailOutboxService.LINK_EXPIRES_AT);
        return expiresAt != null && !now.isBefore(Instant.parse(expiresAt.toString()));
    }

    private void fail(EmailOutbox email, String reason) {
        email.setStatus(EmailStatus.FAILED);
        email.setLastError(reason);
        email.setParams(Map.of());
        log.error("Email {} ({}) gave up: {}", email.getId(), email.getTemplateKey(), reason);
    }
}
```

### Step 7: Run it on a timer

What to do: create two files.

Why: `@ConditionalOnProperty` switches all jobs off in tests. Otherwise a job could send an email in the middle of another test. `usingDbTime()` uses the database's clock, so copies of the app with slightly different clocks still agree.

The lock lasts 2 minutes at most. If the app crashes while holding it, emails wait 2 minutes at the longest. This must stay well under the 10 minutes a reset link lasts.

`src/main/java/com/esplenin/hotel_reservation/config/SchedulingConfig.java`:

```java
package com.esplenin.hotel_reservation.config;

import javax.sql.DataSource;
import net.javacrumbs.shedlock.core.LockProvider;
import net.javacrumbs.shedlock.provider.jdbctemplate.JdbcTemplateLockProvider;
import net.javacrumbs.shedlock.spring.annotation.EnableSchedulerLock;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.scheduling.annotation.EnableScheduling;

/** Background jobs. ShedLock lets one instance run each job. */
@Configuration(proxyBeanMethods = false)
@EnableScheduling
@EnableSchedulerLock(defaultLockAtMostFor = "PT2M")
@ConditionalOnProperty("app.scheduling.enabled")
public class SchedulingConfig {

    @Bean
    LockProvider lockProvider(DataSource dataSource) {
        return new JdbcTemplateLockProvider(JdbcTemplateLockProvider.Configuration.builder()
                .withJdbcTemplate(new JdbcTemplate(dataSource))
                .usingDbTime()
                .build());
    }
}
```

`src/main/java/com/esplenin/hotel_reservation/notifications/EmailOutboxJob.java`:

```java
package com.esplenin.hotel_reservation.notifications;

import net.javacrumbs.shedlock.spring.annotation.SchedulerLock;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

/** Email outbox job (S10). */
@Component
class EmailOutboxJob {

    private final EmailOutboxProcessor processor;

    EmailOutboxJob(EmailOutboxProcessor processor) {
        this.processor = processor;
    }

    @Scheduled(fixedDelayString = "${app.mail.poll-interval}")
    @SchedulerLock(name = "email-outbox")
    void run() {
        processor.processDue();
    }
}
```

### Step 8: Add the tests

What to do: create five files in `src/test/java/com/esplenin/hotel_reservation/`.

Why: they prove the rules without a real mail server. `FakeSmtpServer` pretends to be one, so refusals, slow answers and missing encryption can be tested. `MutableClock` moves time forward, so a 24-hour wait takes no time.

`EmailOutboxTests.java`:

```java
package com.esplenin.hotel_reservation;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.atLeastOnce;
import static org.mockito.Mockito.doAnswer;
import static org.mockito.Mockito.doThrow;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.times;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import com.esplenin.hotel_reservation.notifications.EmailOutboxProcessor;
import com.esplenin.hotel_reservation.notifications.EmailOutboxService;
import com.esplenin.hotel_reservation.notifications.EmailTemplate;
import jakarta.mail.Session;
import jakarta.mail.internet.MimeMessage;
import java.time.Duration;
import java.time.Instant;
import java.util.Map;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicBoolean;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentCaptor;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.system.CapturedOutput;
import org.springframework.boot.test.system.OutputCaptureExtension;
import org.springframework.context.annotation.Import;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.mail.MailSendException;
import org.springframework.mail.javamail.JavaMailSender;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.transaction.IllegalTransactionStateException;
import org.springframework.transaction.support.TransactionSynchronizationManager;
import org.springframework.transaction.support.TransactionTemplate;

@Import({TestcontainersConfiguration.class, MutableClockConfiguration.class})
@SpringBootTest
@ExtendWith(OutputCaptureExtension.class)
class EmailOutboxTests {

    private static final Instant START = MutableClockConfiguration.START;
    private static final String LINK = "http://localhost:3000/staff/set-password#token=SECRET-TOKEN";

    @Autowired
    EmailOutboxService service;
    @Autowired
    EmailOutboxProcessor processor;
    @Autowired
    MutableClock clock;
    @Autowired
    TransactionTemplate transactions;
    @Autowired
    JdbcTemplate jdbc;
    @MockitoBean
    JavaMailSender mailSender;

    @BeforeEach
    void setUp() {
        jdbc.update("delete from email_outbox");
        clock.set(START);
        when(mailSender.createMimeMessage()).thenAnswer(call -> new MimeMessage((Session) null));
    }

    @Test
    void queueingNeedsATransactionAndRollsBackWithIt() {
        assertThatThrownBy(() -> queue(Duration.ofHours(48))).isInstanceOf(IllegalTransactionStateException.class);

        transactions.executeWithoutResult(status -> {
            queue(Duration.ofHours(48));
            status.setRollbackOnly();
        });

        assertThat(jdbc.queryForObject("select count(*) from email_outbox", Integer.class)).isZero();
    }

    @Test
    void aDueEmailIsSentOnceAndItsSecretIsCleared() throws Exception {
        queueCommitted(Duration.ofHours(48));

        processor.processDue();
        processor.processDue();

        ArgumentCaptor<MimeMessage> sent = ArgumentCaptor.forClass(MimeMessage.class);
        verify(mailSender, times(1)).send(sent.capture());
        assertThat(sent.getValue().getSubject()).isEqualTo("Set up your Esplenin staff account");
        assertThat(sent.getValue().getAllRecipients()[0]).hasToString("ana@example.test");
        String body = sent.getValue().getContent().toString();
        assertThat(body).contains(LINK, "Hello Ana &lt;b&gt;,", "expires in 48 hours");
        assertThat(row()).containsEntry("status", "SENT").containsEntry("params", "{}");
    }

    @Test
    void retriesFollowTheDelaysThenGiveUpWithoutLeakingTheLink(CapturedOutput output) {
        doThrow(new MailSendException("refused " + LINK)).when(mailSender).send(any(MimeMessage.class));
        queueCommitted(Duration.ofHours(48));
        Duration[] delays = {Duration.ofMinutes(1), Duration.ofMinutes(10), Duration.ofHours(1), Duration.ofHours(24)};

        Instant now = START;
        for (Duration delay : delays) {
            processor.processDue();
            assertThat(row()).containsEntry("status", "PENDING");
            clock.set(now.plus(delay).minusMillis(1));
            processor.processDue();
            now = now.plus(delay);
            clock.set(now);
        }
        processor.processDue();

        verify(mailSender, times(5)).send(any(MimeMessage.class));
        assertThat(row()).containsEntry("status", "FAILED").containsEntry("attempts", 5).containsEntry("params", "{}");
        assertThat(row().get("last_error").toString()).doesNotContain("SECRET-TOKEN");
        assertThat(output.getAll()).doesNotContain("SECRET-TOKEN").doesNotContain("ana@example.test");
    }

    @Test
    void anExpiredLinkIsNeverSent() {
        queueCommitted(Duration.ofMinutes(10));
        clock.set(START.plus(Duration.ofMinutes(10)));

        processor.processDue();

        verify(mailSender, never()).send(any(MimeMessage.class));
        assertThat(row()).containsEntry("status", "FAILED").containsEntry("attempts", 0).containsEntry("params", "{}");
    }

    @Test
    void oneBadEmailDoesNotStopTheNext() {
        queueCommitted(Duration.ofHours(48));
        queueCommitted(Duration.ofHours(48));
        doThrow(new MailSendException("down")).doNothing().when(mailSender).send(any(MimeMessage.class));

        processor.processDue();

        assertThat(jdbc.queryForList("select status from email_outbox order by status", String.class))
                .containsExactly("PENDING", "SENT");
    }

    @Test
    void aRowLockedByAnotherInstanceIsSkipped() {
        queueCommitted(Duration.ofHours(48));

        transactions.executeWithoutResult(status -> {
            jdbc.queryForList("select id from email_outbox for update");
            CompletableFuture.runAsync(processor::processDue).orTimeout(10, TimeUnit.SECONDS).join();
        });

        verify(mailSender, never()).send(any(MimeMessage.class));
        processor.processDue();
        verify(mailSender, times(1)).send(any(MimeMessage.class));
    }

    @Test
    void theResetTemplateRenders() throws Exception {
        transactions.executeWithoutResult(status -> service.queueSecretLink(EmailTemplate.PASSWORD_RESET,
                "ana@example.test", null, "en", Map.of("name", "Ana", "link", LINK, "minutes", 10),
                START.plus(Duration.ofMinutes(10))));

        processor.processDue();

        ArgumentCaptor<MimeMessage> sent = ArgumentCaptor.forClass(MimeMessage.class);
        verify(mailSender).send(sent.capture());
        assertThat(sent.getValue().getSubject()).isEqualTo("Reset your Esplenin password");
        assertThat(sent.getValue().getContent().toString()).contains(LINK, "expires in 10 minutes");
    }

    // --- M-2: nothing repeats without end, nothing blocks the queue ---

    @Test
    void aResultThatCannotBeSavedStillCountsTheAttemptAndIsTriedAgainLater() {
        queueCommitted(Duration.ofHours(48));
        jdbc.execute("""
                create function refuse_sent() returns trigger language plpgsql as
                $$ begin if new.status = 'SENT' then raise exception 'disk full'; end if; return new; end $$""");
        jdbc.execute("create trigger refuse_sent before update on email_outbox for each row execute function refuse_sent()");
        try {
            assertThatThrownBy(processor::processDue).hasStackTraceContaining("disk full");
            processor.processDue();
        } finally {
            jdbc.execute("drop function refuse_sent cascade");
        }
        verify(mailSender, times(1)).send(any(MimeMessage.class));
        assertThat(row()).containsEntry("status", "PENDING").containsEntry("attempts", 1);

        clock.set(START.plus(Duration.ofMinutes(5)));
        processor.processDue();

        assertThat(row()).containsEntry("status", "SENT").containsEntry("attempts", 2);
    }

    @Test
    void anEmailInterruptedOnItsLastAttemptIsNotSentAgain() {
        queueCommitted(Duration.ofHours(48));
        jdbc.update("update email_outbox set attempts = 5");

        processor.processDue();

        verify(mailSender, never()).send(any(MimeMessage.class));
        assertThat(row()).containsEntry("status", "FAILED").containsEntry("params", "{}");
    }

    @Test
    void aCrashWhileSendingStillCountsTheAttempt() {
        queueCommitted(Duration.ofHours(48));
        queueCommitted(Duration.ofHours(48));
        doThrow(new StackOverflowError()).doNothing().when(mailSender).send(any(MimeMessage.class));

        assertThatThrownBy(processor::processDue).isInstanceOf(StackOverflowError.class);
        processor.processDue();

        assertThat(jdbc.queryForList("select status || attempts from email_outbox order by 1", String.class))
                .containsExactly("PENDING1", "SENT1");
    }

    @Test
    void unreadableParamsFailAndDoNotBlockTheNextEmail() {
        queueCommitted(Duration.ofHours(48));
        jdbc.update("update email_outbox set params = '{\"linkExpiresAt\": \"soon\"}', next_attempt_at = next_attempt_at - interval '2 hours'");
        queueCommitted(Duration.ofHours(48));
        jdbc.update("update email_outbox set params = 'null', next_attempt_at = next_attempt_at - interval '1 hour' "
                + "where params ->> 'link' is not null");
        queueCommitted(Duration.ofHours(48));

        processor.processDue();

        assertThat(jdbc.queryForList("select status from email_outbox order by status", String.class))
                .containsExactly("FAILED", "FAILED", "SENT");
    }

    @Test
    void noDatabaseTransactionIsOpenWhileSending() {
        queueCommitted(Duration.ofHours(48));
        AtomicBoolean open = new AtomicBoolean(true);
        doAnswer(call -> {
            open.set(TransactionSynchronizationManager.isActualTransactionActive());
            return null;
        }).when(mailSender).send(any(MimeMessage.class));

        processor.processDue();

        assertThat(open).isFalse();
    }

    // --- L-1, L-3, L-5, L-7, L-8 ---

    @Test
    void aSlowRunStopsStartingNewEmailsAfterAMinute() {
        queueCommitted(Duration.ofHours(48));
        queueCommitted(Duration.ofHours(48));
        doAnswer(call -> {
            clock.set(clock.instant().plusSeconds(60));
            return null;
        }).when(mailSender).send(any(MimeMessage.class));

        processor.processDue();
        verify(mailSender, times(1)).send(any(MimeMessage.class));

        processor.processDue();
        verify(mailSender, times(2)).send(any(MimeMessage.class));
    }

    @Test
    void aRefusedRowDoesNotPutTheAddressOrLinkInTheLogs(CapturedOutput output) {
        assertThatThrownBy(() -> transactions.executeWithoutResult(status -> service.queueSecretLink(
                EmailTemplate.PASSWORD_RESET, "ana@example.test", null, "en_US",
                Map.of("name", "Ana", "link", LINK, "minutes", 10), START.plus(Duration.ofMinutes(10)))))
                .hasStackTraceContaining("email_outbox_locale_format");

        assertThat(output.getAll()).contains("email_outbox_locale_format")
                .doesNotContain("ana@example.test").doesNotContain("SECRET");
    }

    @Test
    void anEmailWithAMissingValueIsRefused() {
        assertThatThrownBy(() -> transactions.executeWithoutResult(status -> service.queueSecretLink(
                EmailTemplate.PASSWORD_RESET, "ana@example.test", null, "en",
                Map.of("name", "Ana", "url", LINK, "minutes", 10), START.plus(Duration.ofMinutes(10)))))
                .isInstanceOf(IllegalArgumentException.class).message().doesNotContain("SECRET-TOKEN");
    }

    @Test
    void aGroupAddressIsNotSent() {
        transactions.executeWithoutResult(status -> service.queueSecretLink(EmailTemplate.PASSWORD_RESET,
                "g:a@x.test,b@y.test;", null, "en", Map.of("name", "Ana", "link", LINK, "minutes", 10),
                START.plus(Duration.ofHours(1))));

        processor.processDue();

        verify(mailSender, never()).send(any(MimeMessage.class));
        assertThat(row()).containsEntry("status", "PENDING").containsEntry("attempts", 1);
    }

    @Test
    void theRowsLanguageIsUsedAndTheMarkedLanguageMatchesTheText() throws Exception {
        assertThat(sentReset("fr")).contains("lang=\"fr\"", "TEST-FR corps");
        assertThat(sentReset("ja")).contains("lang=\"en\"", "We received a request");
    }

    private String sentReset(String locale) throws Exception {
        transactions.executeWithoutResult(status -> service.queueSecretLink(EmailTemplate.PASSWORD_RESET,
                "ana@example.test", null, locale, Map.of("name", "Ana", "link", LINK, "minutes", 10),
                START.plus(Duration.ofMinutes(10))));
        processor.processDue();
        ArgumentCaptor<MimeMessage> sent = ArgumentCaptor.forClass(MimeMessage.class);
        verify(mailSender, atLeastOnce()).send(sent.capture());
        return sent.getValue().getContent().toString();
    }

    private void queueCommitted(Duration linkTtl) {
        transactions.executeWithoutResult(status -> queue(linkTtl));
    }

    private void queue(Duration linkTtl) {
        service.queueSecretLink(EmailTemplate.EMPLOYEE_INVITATION, "Ana@Example.test", null, "en",
                Map.of("name", "Ana <b>", "link", LINK, "hours", 48), START.plus(linkTtl));
    }

    private Map<String, Object> row() {
        return jdbc.queryForMap("select status, attempts, params::text as params, last_error from email_outbox");
    }
}
```

`EmailOutboxJobTests.java`:

```java
package com.esplenin.hotel_reservation;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.timeout;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import com.esplenin.hotel_reservation.notifications.EmailOutboxService;
import com.esplenin.hotel_reservation.notifications.EmailTemplate;
import jakarta.mail.Session;
import jakarta.mail.internet.MimeMessage;
import java.time.Duration;
import java.util.Map;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.context.annotation.Import;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.mail.javamail.JavaMailSender;
import org.springframework.test.annotation.DirtiesContext;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.transaction.support.TransactionTemplate;

/** The scheduled job is wired up and takes the ShedLock lock. */
@Import({TestcontainersConfiguration.class, MutableClockConfiguration.class})
@SpringBootTest(properties = {"app.scheduling.enabled=true", "app.mail.poll-interval=1s"})
@DirtiesContext
class EmailOutboxJobTests {

    @Autowired
    EmailOutboxService service;
    @Autowired
    TransactionTemplate transactions;
    @Autowired
    JdbcTemplate jdbc;
    @MockitoBean
    JavaMailSender mailSender;

    @Test
    void theJobSendsQueuedEmails() {
        when(mailSender.createMimeMessage()).thenAnswer(call -> new MimeMessage((Session) null));
        transactions.executeWithoutResult(status -> service.queueSecretLink(EmailTemplate.PASSWORD_RESET,
                "ana@example.test", null, "en", Map.of("name", "Ana", "link", "http://localhost", "minutes", 10),
                MutableClockConfiguration.START.plus(Duration.ofMinutes(10))));

        verify(mailSender, timeout(10_000)).send(any(MimeMessage.class));
        assertThat(jdbc.queryForObject("select count(*) from shedlock where name = 'email-outbox'", Integer.class))
                .isEqualTo(1);
    }
}
```

`FakeSmtpServer.java`:

```java
package com.esplenin.hotel_reservation;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.OutputStream;
import java.net.InetAddress;
import java.net.ServerSocket;
import java.net.Socket;
import java.nio.charset.StandardCharsets;
import java.util.List;
import java.util.Locale;
import java.util.concurrent.CopyOnWriteArrayList;

/** A tiny mail server for tests: no encryption, and replies the test can choose. */
final class FakeSmtpServer {

    final List<String> commands = new CopyOnWriteArrayList<>();
    final List<String> delivered = new CopyOnWriteArrayList<>();
    volatile String recipientReply;
    volatile String dataReply;
    volatile long dataDelayMillis;
    private final ServerSocket socket;

    FakeSmtpServer() {
        reset();
        try {
            socket = new ServerSocket(0, 10, InetAddress.getLoopbackAddress());
        } catch (IOException e) {
            throw new IllegalStateException(e);
        }
        Thread.ofVirtual().start(this::acceptAll);
    }

    int port() {
        return socket.getLocalPort();
    }

    void reset() {
        commands.clear();
        delivered.clear();
        recipientReply = "250 OK";
        dataReply = "250 OK";
        dataDelayMillis = 0;
    }

    private void acceptAll() {
        while (true) {
            try {
                Socket client = socket.accept();
                Thread.ofVirtual().start(() -> talk(client));
            } catch (IOException e) {
                return;
            }
        }
    }

    private void talk(Socket client) {
        try (client; var in = new BufferedReader(new InputStreamReader(client.getInputStream(), StandardCharsets.UTF_8));
                OutputStream out = client.getOutputStream()) {
            reply(out, "220 fake");
            for (String line = in.readLine(); line != null; line = in.readLine()) {
                String command = line.split("[ :]")[0].toUpperCase(Locale.ROOT);
                commands.add(command);
                switch (command) {
                    case "EHLO" -> reply(out, "250-fake\r\n250 AUTH PLAIN LOGIN");
                    case "RCPT" -> reply(out, recipientReply);
                    case "DATA" -> {
                        reply(out, "354 go");
                        StringBuilder mail = new StringBuilder();
                        for (String part = in.readLine(); part != null && !part.equals("."); part = in.readLine()) {
                            mail.append(part).append('\n');
                        }
                        delivered.add(mail.toString());
                        Thread.sleep(dataDelayMillis);
                        reply(out, dataReply);
                    }
                    case "QUIT" -> {
                        reply(out, "221 bye");
                        return;
                    }
                    default -> reply(out, "250 OK");
                }
            }
        } catch (IOException | InterruptedException e) {
            // The client went away.
        }
    }

    private static void reply(OutputStream out, String text) throws IOException {
        out.write((text + "\r\n").getBytes(StandardCharsets.UTF_8));
        out.flush();
    }
}
```

`EmailServerTests.java`:

```java
package com.esplenin.hotel_reservation;

import static org.assertj.core.api.Assertions.assertThat;

import com.esplenin.hotel_reservation.notifications.EmailOutboxProcessor;
import com.esplenin.hotel_reservation.notifications.EmailOutboxService;
import com.esplenin.hotel_reservation.notifications.EmailTemplate;
import java.time.Duration;
import java.util.Map;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.context.annotation.Import;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import org.springframework.transaction.support.TransactionTemplate;

/** The real mail sender against a fake mail server: refusals and a slow answer. */
@Import({TestcontainersConfiguration.class, MutableClockConfiguration.class})
@SpringBootTest
class EmailServerTests {

    static final FakeSmtpServer SERVER = new FakeSmtpServer();

    @DynamicPropertySource
    static void mailServer(DynamicPropertyRegistry registry) {
        registry.add("spring.mail.host", () -> "127.0.0.1");
        registry.add("spring.mail.port", SERVER::port);
    }

    @Autowired
    EmailOutboxService service;
    @Autowired
    EmailOutboxProcessor processor;
    @Autowired
    MutableClock clock;
    @Autowired
    TransactionTemplate transactions;
    @Autowired
    JdbcTemplate jdbc;

    @BeforeEach
    void setUp() {
        SERVER.reset();
        jdbc.update("delete from email_outbox");
        clock.set(MutableClockConfiguration.START);
        transactions.executeWithoutResult(status -> service.queueSecretLink(EmailTemplate.PASSWORD_RESET,
                "ana@example.test", null, "en",
                Map.of("name", "Ana", "link", "http://localhost:3000/#token=SECRET-TOKEN", "minutes", 10),
                MutableClockConfiguration.START.plus(Duration.ofMinutes(10))));
    }

    @Test
    void aWrongAddressAndADailyLimitCanBeToldApart() {
        SERVER.recipientReply = "550 no such user ana@example.test";
        processor.processDue();
        assertThat(row().get("last_error").toString()).endsWith(" 550").doesNotContain("ana@");

        SERVER.reset();
        SERVER.dataReply = "452 daily limit reached";
        clock.set(MutableClockConfiguration.START.plus(Duration.ofMinutes(1)));
        processor.processDue();
        assertThat(row().get("last_error").toString()).endsWith(" 452");
        assertThat(row()).containsEntry("status", "PENDING");
    }

    @Test
    void aServerThatTakesSixSecondsToAcceptGetsOneCopy() {
        SERVER.dataDelayMillis = 6_000;

        processor.processDue();

        assertThat(SERVER.delivered).hasSize(1);
        assertThat(row()).containsEntry("status", "SENT");
    }

    private Map<String, Object> row() {
        return jdbc.queryForMap("select status, last_error from email_outbox");
    }
}
```

`EmailEncryptionTests.java`:

```java
package com.esplenin.hotel_reservation;

import static org.assertj.core.api.Assertions.assertThat;

import com.esplenin.hotel_reservation.notifications.EmailOutboxProcessor;
import com.esplenin.hotel_reservation.notifications.EmailOutboxService;
import com.esplenin.hotel_reservation.notifications.EmailTemplate;
import java.time.Duration;
import java.util.Map;
import org.junit.jupiter.api.AfterAll;
import org.junit.jupiter.api.BeforeAll;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.logging.LoggingSystem;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.context.annotation.Import;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import org.springframework.transaction.support.TransactionTemplate;

/** Staging and prod never sign in to the mail server, or send, without encryption. */
@Import({TestcontainersConfiguration.class, MutableClockConfiguration.class})
@SpringBootTest(properties = {"spring.mail.username=user", "spring.mail.password=not-a-real-password"})
@ActiveProfiles("staging")
class EmailEncryptionTests {

    // Same reason as in StructuredLoggingTests: keep the staging log format to this class.
    @BeforeAll
    @AfterAll
    static void resetLogging() {
        LoggingSystem.get(EmailEncryptionTests.class.getClassLoader()).cleanUp();
    }

    static final FakeSmtpServer SERVER = new FakeSmtpServer();

    @DynamicPropertySource
    static void mailServer(DynamicPropertyRegistry registry) {
        registry.add("spring.mail.host", () -> "127.0.0.1");
        registry.add("spring.mail.port", SERVER::port);
    }

    @Autowired
    EmailOutboxService service;
    @Autowired
    EmailOutboxProcessor processor;
    @Autowired
    MutableClock clock;
    @Autowired
    TransactionTemplate transactions;
    @Autowired
    JdbcTemplate jdbc;

    @BeforeEach
    void setUp() {
        SERVER.reset();
        jdbc.update("delete from email_outbox");
        clock.set(MutableClockConfiguration.START);
        transactions.executeWithoutResult(status -> service.queueSecretLink(EmailTemplate.PASSWORD_RESET,
                "ana@example.test", null, "en",
                Map.of("name", "Ana", "link", "http://localhost:3000/#token=SECRET-TOKEN", "minutes", 10),
                MutableClockConfiguration.START.plus(Duration.ofMinutes(10))));
    }

    @Test
    void aServerWithoutEncryptionGetsNoPasswordAndNoEmail() {
        processor.processDue();

        assertThat(SERVER.commands).contains("EHLO").doesNotContain("AUTH", "MAIL", "DATA");
        assertThat(row()).containsEntry("status", "PENDING");
    }

    private Map<String, Object> row() {
        return jdbc.queryForMap("select status, last_error from email_outbox");
    }
}
```

## Common mistakes

- **Calling `queueSecretLink` without a transaction.** It throws `IllegalTransactionStateException`. Put `@Transactional` on the calling service method.
- **Sending an email directly from a feature.** Always queue it. The schema says never to send mail inside a request.
- **Logging `params` or a whole email row.** It holds the secret link. Log the row's id only.
- **Using `th:utext` in a template.** It does not make values safe. Use `th:text`.
- **Leaving a value out of the `params` map.** `queueSecretLink` throws `IllegalArgumentException`. An invitation needs `name`, `link` and `hours`. A reset needs `name`, `link` and `minutes`.
- **Making the job method `private` or `final`.** ShedLock then cannot wrap it, so the lock is not taken.

## How to check it works

**1. Run only the new tests** (Docker must be running):

```powershell
.\mvnw.cmd test "-Dtest=Email*Tests"
```

Expect: 21 tests run, 0 failures.

**2. Run everything:**

```powershell
.\mvnw.cmd verify
```

Expect: `BUILD SUCCESS`, 160 tests.

**3. See a real email.** Start the app and leave it running:

```powershell
.\mvnw.cmd spring-boot:run
```

In a second terminal, open the local database:

```powershell
docker compose exec postgres sh -c 'psql -U $POSTGRES_USER -d $POSTGRES_DB'
```

Paste this, then press Enter:

```sql
INSERT INTO email_outbox (id, recipient_email, template_key, locale, params, status, attempts, next_attempt_at)
VALUES (gen_random_uuid(), 'ana@example.test', 'PASSWORD_RESET', 'en',
        '{"name": "Ana", "link": "http://localhost:3000/staff/set-password#token=TEST", "minutes": 10, "linkExpiresAt": "2099-01-01T00:00:00Z"}',
        'PENDING', 0, now());
```

Wait 30 seconds, then open http://localhost:8025 (Mailpit). Expect: one email, "Reset your Esplenin password".

Then run this in the same database window:

```sql
SELECT status, attempts, params, last_error FROM email_outbox;
```

Expect: `SENT`, `1`, `{}` and an empty error.

**4. See an expired link refused.** Run the `INSERT` again with `2020-01-01T00:00:00Z` as `linkExpiresAt`. Wait 30 seconds and run the `SELECT` again. Expect: no new email in Mailpit, and a row with `FAILED`, `0`, `{}` and `Link expired before the email was sent`.

## Known limits

- **An email can be sent twice, with the same link in both copies.** It happens when the mail server accepts the email but the app never learns that: the app crashes, the result cannot be saved, the connection is cut, or the server takes over 30 seconds to answer.
- **Such an email can end up `FAILED`** even though it arrived.
- **`params` that is not a JSON object blocks the queue.** The app never writes such a row. Only hand-written SQL can.
- **An old link's email can still arrive after a new link replaces it** (audit L-4). Part 4b must cancel it.
- **Brevo click tracking could store the link** (audit L-10). Check that it is off in Part 5.
- **No alert yet.** When an email fails for good, the app logs an error. The alert to a Super Admin comes later (your decision of 2026-12-03).
- **The waits are not strictly exponential.** The schema asks for exponential backoff. Ours get longer each time, but not by the same factor.
- **Emails are HTML only.** There is no plain-text version.

## After you finish

1. Update `context/progress-tracker.md`: what was built, and the test results.
2. In `context/test-cases.md`, do not mark any `Must` case as passing yet. The outbox has no case of its own. It is one piece of TC-011-04 (emails wait and retry when the mail server is down), which also needs booking, and of TC-021-16 (no secrets in logs).
3. Commit message: `feat(notifications): add email outbox and send job`

## Next

`/test`, then `/review`. After 4a is merged: `/guide phase 0 part 4b`.
