# Audit Report — Email Outbox Part 4a

Audited folder: C:\Users\Zhimo\Documents\Projects\Software\Java\Esplenin\hotel-reservation\src
Date: 2026-12-03
Files reviewed: 26

Scope: the uncommitted work on backend branch `feature/email-outbox`, plus the code it relies on (entity base classes, the `email_outbox` and `shedlock` tables in V1, `AppProperties`, `application.yaml`, test support). It was judged for Part 4b, which will send invitation and password reset links.

How it was checked: every file was read, then experiments were run in a copy of the project against real Postgres and a fake mail server. "Proved" below means an experiment showed it.

Short paths: `notifications/` and `config/` mean the packages under `src/main/java/com/esplenin/hotel_reservation/`. Test classes are in `src/test/java/com/esplenin/hotel_reservation/`.

## Summary

| Severity | Count |
| --- | --- |
| Critical | 0 |
| High | 0 |
| Medium | 3 |
| Low | 10 |
| **Total** | 13 |

## Critical
None found

## High
None found

## Medium

### M-1 — Emails can be sent without encryption in staging and production

- **Category:** Security
- **Location:** `src/main/resources/application.yaml` lines 114-117
- **Status:** Confirmed (proved)
- **Problem:** `starttls.enable` means "encrypt if the server offers it". An attacker between our server and Brevo can hide that offer. Then the email, with its secret link, goes out as readable text. The sign-in step also runs without encryption, so the Brevo password is exposed too. In the experiment, with the `prod` profile and a fake server that offered no encryption, the app started its sign-in, sent the link in plain text and marked the row `SENT`. A stolen link lets the attacker set a staff password, even the first Super Admin's. Rated Medium, not High, because the attacker must sit on the network path and nothing is deployed yet. Fix it before staging.
- **How to fix it:**
  1. Add `starttls.required`. The app then refuses to sign in or send without encryption.
  2. Proved in the copy: the app stopped right after the greeting, and the row stayed `PENDING` for a retry.
- **Solution:**

  Before:
  ```yaml
            "[mail.smtp.starttls.enable]": true
  ```
  After:
  ```yaml
            "[mail.smtp.starttls.enable]": true
            "[mail.smtp.starttls.required]": true
  ```

### M-2 — The attempt is counted only after sending, so one email can repeat without end and block the rest

- **Category:** Functionality
- **Location:** `notifications/EmailOutboxProcessor.java` lines 39-70 and 72-75
- **Status:** Confirmed (proved)
- **Problem:** Sending and saving the result share one transaction. Anything that breaks outside the `catch (Exception e)` undoes the whole transaction, including the attempt count. The same row is then the oldest one again, so it goes first on every run. Three cases were proved:
  - **The result cannot be saved** (a database trigger raised an error on update, like a full disk would): 8 runs delivered 8 copies. The row still said 0 attempts, so the 5-attempt limit never applied.
  - **An `Error`, not an `Exception`** (a `StackOverflowError` while sending): 0 attempts counted, and the next email was not sent.
  - **Unreadable `params`** (`linkExpiresAt` of `"soon"`, or JSON `null`): `linkExpired` is outside the `try`. Three runs all crashed, and a good email behind it was never sent. `queueSecretLink` cannot write such a row today. A row added by hand can, and so can a later feature.

  It also keeps a database connection open during the whole mail conversation (seen as `idle in transaction`).
- **How to fix it:**
  1. First transaction: lock the row, count the attempt, set the next try, commit.
  2. Send with no transaction open.
  3. Second transaction: save the result.
  4. The code below was tried in the copy. All 8 existing tests passed. A row with bad `linkExpiresAt` became `FAILED` and the good email went out. Two workers on 30 emails sent each one once. With the update trigger on, it sent 0 copies. With the `StackOverflowError`, that run still stopped, but the attempt was counted.
  5. One case remains: `params` that is not a JSON object (`[...]` or `"..."`) still blocks the queue, because the row cannot be loaded at all. Only hand-written SQL can create it.
  6. Trade-off: no row lock is held while sending. If a send takes over 1 minute and ShedLock's 2 minutes have also run out, another instance could send it again. L-1 limits this.
- **Solution:**

  Before:
  ```java
    public void processDue() {
        int handled = 0;
        while (handled < settings.batchSize() && Boolean.TRUE.equals(transactions.execute(status -> processNext()))) {
            handled++;
        }
    }
    // processNext() and retryOrFail(): send inside the same transaction
  ```
  After (replaces `processDue`, `processNext` and `retryOrFail`; keeps `linkExpired` and `fail`; add `import java.util.UUID;`):
  ```java
    public void processDue() {
        for (int handled = 0; handled < settings.batchSize(); handled++) {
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

    /** Counts the attempt and sets the next one before sending, so a crash can never repeat without end. */
    private List<EmailOutbox> claimNext() {
        Instant now = clock.instant();
        List<EmailOutbox> due = outbox.findByStatusAndNextAttemptAtLessThanEqualOrderByNextAttemptAt(
                EmailStatus.PENDING, now, Limit.of(1));
        due.forEach(email -> claim(email, now));
        return due;
    }

    private void claim(EmailOutbox email, Instant now) {
        List<Duration> delays = settings.retryDelays();
        try {
            if (linkExpired(email, now)) {
                fail(email, "Link expired before the email was sent");
                return;
            }
        } catch (RuntimeException e) {
            fail(email, "Unreadable params: " + e.getClass().getSimpleName());
            return;
        }
        if (email.getAttempts() > delays.size()) {
            fail(email, "Interrupted on the last attempt");
            return;
        }
        email.setAttempts(email.getAttempts() + 1);
        email.setNextAttemptAt(now.plus(delays.get(Math.min(email.getAttempts(), delays.size()) - 1)));
    }

    private void send(EmailOutbox email) {
        String error = null;
        try {
            sender.send(email);
        } catch (Exception e) {
            // Class names only: a message can hold the address or the link.
            error = e.getClass().getSimpleName() + " / "
                    + NestedExceptionUtils.getMostSpecificCause(e).getClass().getSimpleName();
        }
        String result = error;
        transactions.executeWithoutResult(status -> record(email.getId(), result));
    }

    private void record(UUID id, String error) {
        EmailOutbox email = outbox.findById(id).orElseThrow();
        if (error == null) {
            email.setStatus(EmailStatus.SENT);
            email.setSentAt(clock.instant());
            email.setLastError(null);
            email.setParams(Map.of());
        } else if (email.getAttempts() > settings.retryDelays().size()) {
            fail(email, error);
        } else {
            email.setLastError(error);
            log.warn("Email {} ({}) failed on attempt {}: {}", email.getId(), email.getTemplateKey(),
                    email.getAttempts(), error);
        }
    }
  ```

### M-3 — A mail server that takes over 5 seconds to accept causes duplicate emails

- **Category:** Functionality
- **Location:** `src/main/resources/application.yaml` lines 39-43; `notifications/EmailOutboxProcessor.java` lines 60-68
- **Status:** Confirmed (proved)
- **Problem:** After the email is handed over, the server may check it before saying "accepted". Our 5-second limit stops waiting, counts a failure and sends again later, although the server already has the email. Two experiments:
  - The server answered after 6 seconds: 2 attempts delivered 2 copies, and the row was still `PENDING`.
  - The server accepted, then cut the connection before the goodbye step: 4 attempts delivered 4 copies.

  After 5 attempts, a delivered email would be marked `FAILED`. The guide says duplicates need a crash and are rare, which is not true. All copies hold the same link, so this confuses people but is not a security hole.
- **How to fix it:**
  1. Raise the read limit to 30 seconds. Keep the connect limit at 5 seconds. Proved in the copy: the 6-second server then got 1 copy and the row became `SENT`.
  2. Do L-1 together with this, because longer waits make slow runs longer.
  3. The cut-connection case is rare and stays. Correct the guide's "Known limits".
- **Solution:**

  Before:
  ```yaml
            "[mail.smtp.timeout]": 5000
  ```
  After:
  ```yaml
            "[mail.smtp.timeout]": 30000
  ```

## Low

### L-1 — A slow mail server makes one run outlast the 2-minute lock and holds up all jobs

- **Category:** Functionality
- **Location:** `notifications/EmailOutboxProcessor.java` lines 39-44; `config/SchedulingConfig.java` line 16
- **Status:** Confirmed (the time of one email was proved; the rest is arithmetic)
- **Problem:** The 5-second limit is per reply, not per email. With 4 seconds per reply, one email took 32 seconds and still succeeded. Twenty of those take about 640 seconds, over 5 times the lock. Locked rows are skipped, so nothing is sent twice. But Spring runs scheduled jobs on one thread by default, so future jobs wait, and a 10-minute reset link can expire in the queue. Rated Low because it needs an unusually slow server.
- **How to fix it:**
  1. Stop starting new emails after 60 seconds. The next run, 30 seconds later, continues.
  2. When a second job is added, set `spring.task.scheduling.pool.size` above 1.
- **Solution (not run):**

  Before (with M-2 applied):
  ```java
        for (int handled = 0; handled < settings.batchSize(); handled++) {
  ```
  After:
  ```java
        Instant stopAt = clock.instant().plusSeconds(60);
        for (int handled = 0; handled < settings.batchSize() && clock.instant().isBefore(stopAt); handled++) {
  ```

### L-2 — `last_error` does not say why the server refused the email

- **Category:** Functionality
- **Location:** `notifications/EmailOutboxProcessor.java` lines 78-80
- **Status:** Confirmed (proved)
- **Problem:** A wrong address (550) and a reached daily limit (452) both save `MailSendException / MailSendException`. Spring keeps the real error in `getMessageExceptions()`, not in the cause. Nobody can tell the two apart.
- **How to fix it:**
  1. Use the first message exception when there is one.
  2. Keep saving class names only, never messages. If the project wants the SMTP code as well, store just the number.
- **Solution (not run; add `import org.springframework.mail.MailSendException;`):**

  Before:
  ```java
        String error = e.getClass().getSimpleName() + " / "
                + NestedExceptionUtils.getMostSpecificCause(e).getClass().getSimpleName();
  ```
  After:
  ```java
        Throwable cause = e instanceof MailSendException m && m.getMessageExceptions().length > 0
                ? m.getMessageExceptions()[0] : e;
        String error = e.getClass().getSimpleName() + " / "
                + NestedExceptionUtils.getMostSpecificCause(cause).getClass().getSimpleName();
  ```

### L-3 — A refused insert logs the full email address and the start of the link

- **Category:** Data leak
- **Location:** `notifications/EmailOutboxService.java` lines 38-39; `src/main/resources/application.yaml` lines 10-15
- **Status:** Confirmed (proved)
- **Problem:** When Postgres refuses a row, its error lists the row's values, and Hibernate logs that. Queueing with locale `en_US` logged `Failing row contains (..., ana@example.test, ..., {"link": "http://localhost:3000/staff/set-password#token=SECRET-...`. Postgres cuts each value at 64 bytes, so only the start of the token shows. That token is also undone with the transaction, so it is useless. The full address still breaks the "mask emails" rule. Rated Low because employee locales have the same CHECK as the outbox, so this should not happen with stored locales.
- **How to fix it:**
  1. Turn off the detail part of Postgres errors. Proved in the copy: the line was gone.
  2. In 4b, pass the stored `preferred_locale`, not `Locale.toString()` (which gives `en_US`).
- **Solution:**

  Before:
  ```yaml
            maximum-pool-size: ${SPRING_DATASOURCE_HIKARI_MAXIMUM_POOL_SIZE:10}
  ```
  After:
  ```yaml
            maximum-pool-size: ${SPRING_DATASOURCE_HIKARI_MAXIMUM_POOL_SIZE:10}
            data-source-properties:
                # Error details list row values, such as emails and links
                logServerErrorDetail: false
  ```

### L-4 — An old link's email is still sent after a newer link replaces it

- **Category:** Functionality
- **Location:** `notifications/EmailOutboxService.java` lines 33-40
- **Status:** Confirmed by reading; not run
- **Problem:** Part 4b will replace links (running the seed again, or a second reset request). The service cannot cancel the waiting email for the old link. That email can be retried and arrive after the new one, and its link gives `TOKEN_INVALID`. The person opens the latest email and it does not work. Safe, but confusing.
- **How to fix it:**
  1. In 4b, when a token is revoked, fail the waiting rows with the same template and employee in the same transaction, and empty their `params`.
  2. The final name and wording depend on 4b's token code, so no code is given here.

### L-5 — An email with missing values is sent anyway, and its link is then wiped

- **Category:** Functionality
- **Location:** `notifications/EmailOutboxService.java` lines 34-39; `src/main/resources/templates/email/employee-invitation.html` lines 5-8; `src/main/resources/templates/email/password-reset.html` lines 5-8
- **Status:** Confirmed (proved)
- **Problem:** With the link under the wrong name (`url`), the email said "Hello null", had an empty link, and "expires in null hours". The row became `SENT` and its `params` were emptied, so the link is gone. The guide lists this as a mistake to avoid, but nothing checks it.
- **How to fix it:**
  1. List each template's needed values in `EmailTemplate`, and refuse in `queueSecretLink` when one is missing. Then a typo fails in the first test.
- **Solution (not run):**

  Before:
  ```java
        Map<String, Object> stored = new HashMap<>(params);
  ```
  After:
  ```java
        if (!params.keySet().containsAll(template.requiredParams())) {
            throw new IllegalArgumentException(template + " needs " + template.requiredParams());
        }
        Map<String, Object> stored = new HashMap<>(params);
  ```
  In `EmailTemplate`, add a `Set<String> requiredParams` value: `name`, `link`, `hours` for the invitation, and `name`, `link`, `minutes` for the reset.

### L-6 — Wrong mail settings are accepted at startup

- **Category:** Functionality
- **Location:** `config/AppProperties.java` lines 57-63; `notifications/EmailOutboxJob.java` line 17
- **Status:** Confirmed (delays and sender address proved; `poll-interval` by reading)
- **Problem:** The app started with delays `0s,-1m,0s,0s`, and one run then used all 5 attempts at once. It also started with `MAIL_FROM_ADDRESS=not an address`. `poll-interval` is not checked at all. These mistakes should stop startup.
- **How to fix it:**
  1. Add limits to the record. `@DurationMin` comes from Hibernate Validator, which the project already has.
  2. Add `pollInterval` to the record only for the check. `@Scheduled` can keep its placeholder.
- **Solution (not run; imports `jakarta.validation.constraints.Email` and `org.hibernate.validator.constraints.time.DurationMin`):**

  Before:
  ```java
            @NotBlank @Pattern(regexp = RESOLVED, message = "is not set") String fromAddress,
            @NotBlank @Pattern(regexp = RESOLVED, message = "is not set") String fromName,
            @NotEmpty List<@NotNull Duration> retryDelays,
  ```
  After:
  ```java
            @NotBlank @Email @Pattern(regexp = RESOLVED, message = "is not set") String fromAddress,
            @NotBlank @Pattern(regexp = RESOLVED, message = "is not set") String fromName,
            @NotEmpty List<@NotNull @DurationMin(seconds = 1) Duration> retryDelays,
  ```

### L-7 — A specially written recipient sends one secret link to two people

- **Category:** Security
- **Location:** `notifications/EmailSender.java` line 42
- **Status:** Confirmed (proved)
- **Problem:** An address in "group" form, `g:a@x.test,b@y.test;`, was sent to both people. The outbox does not check address form. Adding headers through line breaks does not work, and neither does a plain comma list: both were refused. Rated Low because only trusted code calls the service, and `@Email` refuses group addresses (checked).
- **How to fix it:**
  1. In 4b, put `@Email` on every email input, including the seed command's, which has no form validation of its own.
  2. As a second guard, refuse anything that is not one plain address.
- **Solution (the check was tried on its own; imports `jakarta.mail.internet.AddressException` and `jakarta.mail.internet.InternetAddress`):**

  Before:
  ```java
        helper.setTo(email.getRecipientEmail());
  ```
  After:
  ```java
        InternetAddress to = new InternetAddress(email.getRecipientEmail(), true);
        if (to.isGroup()) {
            throw new AddressException("Group address");
        }
        helper.setTo(to);
  ```

### L-8 — An English email can say it is in another language

- **Category:** Functionality
- **Location:** `src/main/resources/templates/email/employee-invitation.html` line 2; `src/main/resources/templates/email/password-reset.html` line 2
- **Status:** Confirmed (proved)
- **Problem:** Only English texts exist. With locale `fr`, the email has English text but `<html lang="fr">`. A screen reader would read English with French sounds. It also affects any locale without its own file.
- **How to fix it:**
  1. Take the language from the message file, so it always matches the text.
  2. Add `email.lang=en` to `email.properties`, and the right value to each later language file.
- **Solution (not run):**

  Before:
  ```html
  <html xmlns:th="http://www.thymeleaf.org" th:lang="${#locale.toLanguageTag()}">
  ```
  After:
  ```html
  <html xmlns:th="http://www.thymeleaf.org" th:lang="#{email.lang}">
  ```

### L-9 — The tests miss some of what the outbox must do

- **Category:** Maintainability
- **Location:** `EmailOutboxTests.java` lines 38-180; `EmailOutboxJobTests.java` lines 25-51; `AppPropertiesTests.java` line 22
- **Status:** Confirmed (first point proved, the rest by reading)
- **Problem:** The main tests are good. Removing `SKIP LOCKED`, removing `@SchedulerLock`, or saving the error message each made a test fail. Gaps:
  - Changing the code to always use English failed no test, so "in the row's locale" is untested.
  - The schema checklist asks for a test that a crash after commit still delivers the email. There is none.
  - Every test replaces the mail sender, so timeouts, encryption and real server refusals are never tested.
  - Nothing tests the new `AppProperties.Mail` checks.
- **How to fix it:**
  1. Add a test-only `email_fr.properties` and one test that checks the text is French.
  2. Add a test for M-2: make the result save fail once, then check that the attempt was counted and the email is delivered on the next try.
  3. Add `Mail` cases to `AppPropertiesTests`.

### L-10 — Brevo link tracking could expose the token

- **Category:** Data leak
- **Location:** `src/main/resources/templates/email/employee-invitation.html` line 7; `src/main/resources/templates/email/password-reset.html` line 7
- **Status:** Unconfirmed — Brevo account settings cannot be seen from the code, and nothing was sent through Brevo
- **Problem:** Email services can replace links with their own tracking links. The token was put after `#` so it never reaches a server log. If Brevo tracks clicks, the whole link, token included, is stored in the tracking link, and clicks go through Brevo first.
- **How to fix it:**
  1. In Part 5 (staging), check that click tracking is off for these emails, and read the link in a received email.
  2. Add this to the Part 5 checklist.

## Top Priorities
1. M-1 — one line; without it, secret links and the Brevo password can be read on the network
2. M-2 — one bad email can repeat without end and stop all other emails
3. M-3 — normal slow servers cause duplicates and wrong `FAILED` results
4. L-1 — should be done together with M-3
5. L-4 and L-5 — settle these before Part 4b starts queueing links
