# Guide: Phase 0 Part 4c, the password pages

Branch: `feature/auth-passwords` in `frontend/`, the same name as Part 4b (Part 4 decision). Merge the backend part first.

Code blocks that start with a file path are the full contents of that file, unless the step says "add" or "change".

## Goal

The forgot-password and set-password pages talk to the real backend. A person asks for a reset link, opens it from the email, chooses a password, and signs in with it. An invited person does the same from the invitation email.

Scope items: 21 (set password, forgot password) and the frontend side of 57 (the first Super Admin sets a password from the invitation). Pages: S04 page 11 (forgot password) and page 12 (`/staff/set-password`).

## What already exists

Frontend PR #17 built both pages with the final look. They check the input and then say "not available yet". They call no endpoint and read no token. `proxy.ts` already lets signed-out people open `/staff/forgot-password` and `/staff/set-password` (plan step 10 is done).

Part 4b adds two endpoints:

- `POST /api/v1/auth/forgot-password` with `{ "email": "..." }`. Always `202` with no body, for every email. Over the limit: `429 TOO_MANY_REQUESTS` with `Retry-After`.
- `POST /api/v1/auth/set-password` with `{ "token": "...", "password": "..." }`. `204` on success. A dead link: `400 TOKEN_INVALID`.

Both need the CSRF header, which `lib/api.ts` already sends.

## How it works

1. **Forgot password.** The page sends the email. Whatever the answer, it shows one message: if the email matches an account, a link is on its way. The page never knows whether the account exists.
2. **The link.** The email holds `/staff/set-password#token=...`. The browser never sends the part after `#` to any server.
3. **Set password.** The page reads the token from the address only when the person submits. Opening the page uses nothing up, so a mail scanner that opens the link does no harm.
4. **After success.** The page goes to `/staff/login`. There is no automatic sign-in (Part 4 plan). After sign-in, the person lands on their role's page, as S04 page 12 says.
5. **Dead link.** `TOKEN_INVALID`, or no token in the address, shows one message that fits invitations and resets.
6. **One password rule.** Set password and sign-in use the same check as the backend: 8 to 64 characters and at most 72 bytes (Part 4 plan: "same rule at sign-in").

## Concepts you need

**URL fragment**: the part of an address after `#`. The browser keeps it and never sends it in a request.
Why you need it: the token sits there so it never reaches Vercel, NGINX or backend logs (Part 4 decision). `useSearchParams()` reads only the part after `?`, so it cannot see the token. Read `window.location.hash` instead.

**Characters, code units and bytes**: in JavaScript, `"😀".length` is 2, because `length` counts UTF-16 code units. `[..."😀"].length` is 1, because spreading a string splits it into characters (code points). In UTF-8, the same emoji is 4 bytes, and `new TextEncoder().encode(value).length` counts them.
Why you need it: the backend counts characters with code points and bytes with UTF-8. If the page counted with `length`, an emoji password could pass the page and fail on the server.

**Zod `refine` and `pipe`**: `refine(check, "code")` adds your own check and a message code. `a.pipe(b)` runs `b` only when `a` passes.
Why you need it: the password rule is two custom checks. At sign-in, `pipe` stops at "Enter your password." before it checks the length.

**`role="status"` and `role="alert"`**: both make a screen reader read new text. `alert` interrupts at once and is for errors. `status` waits for a pause and is for good news.
Why you need it: "a link is on its way" is not an error, so it must not use `FormAlert`, which is red and interrupts.

**Playwright `page.route`**: it answers the page's requests inside the test browser, so no backend runs.
Why you need it: the page tests in `e2e/auth-pages.spec.ts` need no backend today, and they stay that way. The real backend is checked by hand at the end.

## Before you start

1. Part 4b is merged into the backend's `main`. Check with `git log --oneline -3` in `hotel-reservation/`.
2. Your `frontend/` checkout is on `feature/design-pages` with uncommitted changes (`global.d.ts`, `i18n/request.ts`, `app/zz-agent1-preview-a/`, `app/zz-agent1-preview-b/`). Commit or stash them on that branch first, so they do not move into this branch.
3. In `frontend/`, run:

```powershell
git switch main
```

```powershell
git pull
```

```powershell
git switch -c feature/auth-passwords
```

4. The test accounts' password must be 8 to 64 characters and at most 72 bytes. After Part 4b, the backend refuses any other password at sign-in with `400 VALIDATION_FAILED`. If yours is shorter, create the accounts again with a longer one ("Create test accounts" in `reports/03-phase-0-part-3c-guide.md`), and set `E2E_PASSWORD` to it.

## Step 1: Let the API client accept an empty `202`

`api()` reads JSON from every success except `204`. Forgot password answers `202` with no body, so `response.json()` would throw.

In `lib/api.ts`, **change** the last line of `api()`:

```ts
    if (!response.ok) throw await toError(response);
    // 202 and 204 carry no body.
    return response.status === 202 || response.status === 204 ? null : response.json();
}
```

## Step 2: Add the shared password rule

One rule for set password and sign-in, so the two can never disagree. It matches the backend's `@StaffPassword`.

`features/auth/password-rule.ts`:

```ts
import { z } from "zod";

// S08 and the backend's @StaffPassword. BCrypt reads only the first 72 bytes.
export const passwordLength = { min: 8, max: 64 };
const maxBytes = 72;

/** Counts characters the way a person does: an emoji is one character, not two. */
export function characterCount(value: string): number {
    return [...value].length;
}

export const staffPassword = z
    .string()
    .refine(
        (value) =>
            characterCount(value) >= passwordLength.min &&
            characterCount(value) <= passwordLength.max,
        "lengthError",
    )
    .refine((value) => new TextEncoder().encode(value).length <= maxBytes, "bytesError");
```

The two codes become messages in Step 7. Both checks run, and the form shows the first error, so a password that is too long in characters gets the length message.

## Step 3: Add the two API calls

`features/auth/password.ts`:

```ts
import { api } from "@/lib/api";

/** The answer is 202 for every email, so there is nothing to read. */
export async function requestPasswordReset(email: string): Promise<void> {
    await api("/auth/forgot-password", { method: "POST", body: JSON.stringify({ email }) });
}

/** The token goes in the body, never in a URL. */
export async function setPassword(token: string, password: string): Promise<void> {
    await api("/auth/set-password", { method: "POST", body: JSON.stringify({ token, password }) });
}
```

They do not take `SESSION_LOCK`. Neither call changes the session cookies. A reset ends the person's sessions on the server, and the next request then gets `401` as usual.

## Step 4: Build the forgot-password form

`EmailForm` stays for `/history`, which has no endpoint yet. The forgot-password page gets its own form that shares the email check.

In `features/auth/email-form.tsx`, **change** the schema and the codes so other forms can use them:

```ts
export const emailSchema = z
    .string()
    .trim()
    .min(1, "emailRequired")
    .max(254, "tooLong")
    .pipe(z.email("emailInvalid"));

const schema = z.object({ email: emailSchema });

export const emailCodes = ["emailRequired", "tooLong", "emailInvalid"] as const;
```

In the same file, rename the one use of `codes` to `emailCodes`. Change the comment above `EmailForm` to:

```ts
/** One email field for /history. It only validates until the backend can send history links. */
```

In `features/auth/field.tsx`, **add** this below `FormAlert`:

```tsx
/** Like FormAlert, for good news: read out at the next pause, not at once. */
export function FormStatus({ children }: { children: ReactNode }) {
    return (
        <p role="status" className="text-sm font-medium text-auth-navy empty:sr-only">
            {children}
        </p>
    );
}
```

`features/auth/forgot-password-form.tsx`:

```tsx
"use client";

import { zodResolver } from "@hookform/resolvers/zod";
import { ArrowRight } from "lucide-react";
import { useTranslations } from "next-intl";
import { useState } from "react";
import { useForm } from "react-hook-form";
import { z } from "zod";
import { Button } from "@/components/ui/button";
import { ApiError } from "@/lib/api";
import { emailCodes, emailSchema } from "./email-form";
import { Field, FormAlert, FormCard, FormStatus } from "./field";
import { requestPasswordReset } from "./password";
import { buttonArrow, primaryButton } from "./styles";

const schema = z.object({ email: emailSchema });
type Values = z.infer<typeof schema>;

/** One message for every email, so the page never shows whether an account exists. */
export function ForgotPasswordForm() {
    const t = useTranslations("ForgotPassword");
    const auth = useTranslations("Auth");
    const [error, setError] = useState("");
    const [sent, setSent] = useState(false);
    const form = useForm<Values>({
        resolver: zodResolver(schema),
        defaultValues: { email: "" },
    });
    const { errors, isSubmitting: busy } = form.formState;
    const code = emailCodes.find((c) => c === errors.email?.message);

    function clear() {
        setError("");
        setSent(false);
    }

    function messageFor(e: unknown): string {
        if (e instanceof ApiError && e.code === "TOO_MANY_REQUESTS" && e.retryAfterSeconds) {
            return t("TOO_MANY_REQUESTS", { minutes: Math.ceil(e.retryAfterSeconds / 60) });
        }
        return auth("UNKNOWN");
    }

    async function onSubmit(values: Values) {
        clear();
        try {
            await requestPasswordReset(values.email);
            setSent(true);
        } catch (e) {
            setError(messageFor(e));
        }
    }

    return (
        <FormCard onSubmit={form.handleSubmit(onSubmit, clear)}>
            <Field
                label={auth("workEmail")}
                type="email"
                autoComplete="username"
                placeholder={auth("workEmailPlaceholder")}
                error={code && auth(code)}
                {...form.register("email")}
            />
            <FormAlert>{!code && error}</FormAlert>
            <FormStatus>{sent && t("sent")}</FormStatus>
            <Button type="submit" disabled={busy} className={primaryButton}>
                {busy ? t("submitting") : t("submit")}
                <ArrowRight aria-hidden="true" className={buttonArrow} />
            </Button>
        </FormCard>
    );
}
```

In `app/(auth)/staff/forgot-password/page.tsx`, **change** the import of `EmailForm` to:

```tsx
import { ForgotPasswordForm } from "@/features/auth/forgot-password-form";
```

Then replace the whole `<EmailForm ... />` element with `<ForgotPasswordForm />`, and delete the line `const auth = useTranslations("Auth");`, which nothing uses now.

## Step 5: Make the set-password form send the password

The token is read at submit, never when the page opens. No token means a dead link: the page shows the message and sends nothing.

`features/auth/set-password-form.tsx`:

```tsx
"use client";

import { zodResolver } from "@hookform/resolvers/zod";
import { ArrowRight, Circle, CircleCheck } from "lucide-react";
import { useTranslations } from "next-intl";
import { useRouter } from "next/navigation";
import { useState } from "react";
import { useForm, useWatch } from "react-hook-form";
import { z } from "zod";
import { Button } from "@/components/ui/button";
import { ApiError } from "@/lib/api";
import { cn } from "@/lib/utils";
import { Field, FormAlert, FormCard } from "./field";
import { setPassword } from "./password";
import { characterCount, passwordLength, staffPassword } from "./password-rule";
import { buttonArrow, primaryButton } from "./styles";

const schema = z
    .object({
        password: staffPassword,
        confirm: z.string(),
    })
    .refine((values) => values.password === values.confirm, {
        path: ["confirm"],
        // Report a mismatch together with a length error, not after it.
        when: () => true,
        message: "matchError",
    });
type Values = z.infer<typeof schema>;

/** After "#", so the token never reaches a server log (Part 4 decision). */
function tokenFromLink(): string | null {
    return new URLSearchParams(window.location.hash.slice(1)).get("token");
}

/** For a reset and an invitation: the token tells the backend which. */
export function SetPasswordForm() {
    const t = useTranslations("SetPassword");
    const auth = useTranslations("Auth");
    const router = useRouter();
    const [error, setError] = useState("");
    const form = useForm<Values>({
        resolver: zodResolver(schema),
        defaultValues: { password: "", confirm: "" },
    });
    const { errors, isSubmitting: busy } = form.formState;
    const [password, confirm] = useWatch({
        control: form.control,
        name: ["password", "confirm"],
    });

    const count = characterCount(password);
    const rules = [
        {
            text: t("lengthRule", passwordLength),
            met: count >= passwordLength.min && count <= passwordLength.max,
        },
        { text: t("matchRule"), met: password !== "" && password === confirm },
    ];

    async function onSubmit(values: Values) {
        setError("");
        const token = tokenFromLink();
        if (!token) {
            setError(t("TOKEN_INVALID"));
            return;
        }
        try {
            await setPassword(token, values.password);
            // No automatic sign-in (Part 4 plan): the person signs in with the new password.
            router.replace("/staff/login");
        } catch (e) {
            const dead = e instanceof ApiError && e.code === "TOKEN_INVALID";
            setError(dead ? t("TOKEN_INVALID") : auth("UNKNOWN"));
        }
    }

    const passwordError =
        errors.password?.message === "bytesError"
            ? auth("bytesError")
            : errors.password && auth("lengthError", passwordLength);

    return (
        <FormCard onSubmit={form.handleSubmit(onSubmit, () => setError(""))}>
            <Field
                label={t("password")}
                type="password"
                autoComplete="new-password"
                placeholder={t("passwordPlaceholder")}
                error={passwordError}
                {...form.register("password")}
            />
            <Field
                label={t("confirm")}
                type="password"
                autoComplete="new-password"
                placeholder={t("confirmPlaceholder")}
                error={errors.confirm && t("matchError")}
                {...form.register("confirm")}
            />
            <ul
                className={
                    "flex flex-wrap gap-x-6 gap-y-1 text-sm font-medium text-auth-muted"
                }
            >
                {rules.map(({ text, met }) => {
                    const Icon = met ? CircleCheck : Circle;
                    return (
                        <li
                            key={text}
                            className={cn(
                                "flex min-w-0 items-start gap-2",
                                met && "text-auth-navy",
                            )}
                        >
                            <Icon
                                aria-hidden="true"
                                className="mt-0.5 hidden size-4 shrink-0 min-[10rem]:block"
                            />
                            <span className="min-w-0">
                                <span className="sr-only">{t(met ? "met" : "notMet")} </span>
                                {text}
                            </span>
                        </li>
                    );
                })}
            </ul>
            <FormAlert>{!errors.password && !errors.confirm && error}</FormAlert>
            <Button type="submit" disabled={busy} className={primaryButton}>
                {busy ? t("submitting") : t("submit")}
                <ArrowRight aria-hidden="true" className={buttonArrow} />
            </Button>
        </FormCard>
    );
}
```

What changed from PR #17: the rule comes from `password-rule.ts` and counts characters with `characterCount`; the form submits; the error state, the busy button and the redirect are new. The rules list and the layout are the same. The only strength hint stays the 8 to 64 character rule (Part 4 decision). The 72-byte limit shows only as an error, when it is broken.

The page itself (`app/(auth)/staff/set-password/page.tsx`) does not change. Its note already links to `/staff/forgot-password`.

## Step 6: Use the same rule at sign-in

The Part 4 plan says the sign-in uses the same password rule, and Part 4b changes the backend's `SignInRequest` to match. The comment above the sign-in schema says it has the same limits as `SignInRequest`, so the page must follow. Without this change, a 7-character password would reach the backend, get `400 VALIDATION_FAILED`, and show "Something went wrong."

In `features/auth/sign-in-form.tsx`, **add** the import:

```tsx
import { passwordLength, staffPassword } from "./password-rule";
```

**Change** the schema and the field codes:

```tsx
// Same limits as the backend's SignInRequest.
const schema = z.object({
    email: z.string().trim().min(1, "emailRequired").max(254, "tooLong"),
    password: z
        .string()
        .refine((value) => value.trim() !== "", "passwordRequired")
        .pipe(staffPassword),
});
type Values = z.infer<typeof schema>;

const fieldCodes = [
    "emailRequired",
    "passwordRequired",
    "tooLong",
    "lengthError",
    "bytesError",
] as const;
```

**Change** `errorOf`:

```tsx
    function errorOf(name: keyof Values) {
        const code = fieldCodes.find((c) => c === form.formState.errors[name]?.message);
        if (!code) return undefined;
        if (code === "passwordRequired") return t(code);
        if (code === "lengthError") return auth(code, passwordLength);
        return auth(code);
    }
```

`lengthError` is handled first because its message needs `min` and `max`. A blank password still gets "Enter your password.": `pipe` stops there.

## Step 7: Add the texts

In `messages/en.json`, **add** to `"Auth"`, and **move** `"lengthError"` there from `"SetPassword"` (both forms use it now):

```json
        "lengthError": "Use {min} to {max} characters.",
        "bytesError": "This password is too long. Use fewer accented letters or symbols.",
        "UNKNOWN": "Something went wrong. Try again."
```

**Add** to `"ForgotPassword"`:

```json
        "submitting": "Sending…",
        "sent": "If the email matches an account, a reset link is on its way. Check your inbox in a few minutes.",
        "TOO_MANY_REQUESTS": "Too many requests. Try again in {minutes, plural, one {# minute} other {# minutes}}."
```

**Add** to `"SetPassword"`:

```json
        "submitting": "Saving…",
        "TOKEN_INVALID": "This link has expired or was already used. Ask for a new reset link, or ask your manager to send a new invitation."
```

Keep `"Auth.notAvailable"`: `/history` still uses it.

The wording of these texts is a suggestion. The docs give only S04's "Ask your manager to send a new invitation" for a dead link, and the decision that one message must fit invitations and resets. Change the words if you like, but keep one message for every email on forgot password.

## Step 8: Update the page tests

The page tests stay backend-free. `fakeBackend` answers the API calls inside the test browser.

In `e2e/auth-pages.spec.ts`, **change** the first import line:

```ts
import { expect, test, type Page } from "@playwright/test";
```

**Add** this below the `// Needs no backend.` line:

```ts
type Answer = { status: number; body?: object; headers?: Record<string, string> };

/** Answers /api/v1 calls in the browser. Returns the body of each request, by path. */
async function fakeBackend(page: Page, answers: Record<string, Answer>) {
    const sent = new Map<string, unknown>();
    await page.route("**/api/v1/**", async (route) => {
        const path = new URL(route.request().url()).pathname.replace("/api/v1", "");
        sent.set(path, route.request().postDataJSON());
        const answer = answers[path] ?? { status: 401, body: { code: "UNAUTHENTICATED" } };
        await route.fulfill({ status: answer.status, json: answer.body, headers: answer.headers });
    });
    return sent;
}
```

Any path not in `answers` gets `401 UNAUTHENTICATED`, like a signed-out visitor.

In the test `"the new password is checked"`, **change** the last line. With no token in the address, the page now shows the dead-link message and sends nothing:

```ts
    await expect(page.getByText("This link has expired or was already used.")).toBeVisible();
```

**Add** these tests at the end of the file:

```ts
test("the password is sent with the token from the link", async ({ page }) => {
    const sent = await fakeBackend(page, { "/auth/set-password": { status: 204 } });
    await page.goto("/staff/set-password#token=abc123");
    await page.getByLabel("New password").fill("new-password-1");
    await page.getByLabel("Confirm password").fill("new-password-1");
    await page.getByRole("button", { name: "Set password" }).click();

    await expect(page).toHaveURL("/staff/login");
    expect(sent.get("/auth/set-password")).toEqual({ token: "abc123", password: "new-password-1" });
});

test("a dead link gets one message", async ({ page }) => {
    await fakeBackend(page, {
        "/auth/set-password": { status: 400, body: { code: "TOKEN_INVALID" } },
    });
    await page.goto("/staff/set-password#token=used");
    await page.getByLabel("New password").fill("new-password-1");
    await page.getByLabel("Confirm password").fill("new-password-1");
    await page.getByRole("button", { name: "Set password" }).click();

    await expect(page.getByText("This link has expired or was already used.")).toBeVisible();
});

test("forgot password shows one message", async ({ page }) => {
    const sent = await fakeBackend(page, { "/auth/forgot-password": { status: 202 } });
    await page.goto("/staff/forgot-password");
    await page.getByLabel("Work email").fill(" anyone@example.test ");
    await page.getByRole("button", { name: "Send reset link" }).click();

    await expect(page.getByText("If the email matches an account")).toBeVisible();
    expect(sent.get("/auth/forgot-password")).toEqual({ email: "anyone@example.test" });
});

test("too many reset requests say when to try again", async ({ page }) => {
    await fakeBackend(page, {
        "/auth/forgot-password": {
            status: 429,
            body: { code: "TOO_MANY_REQUESTS" },
            headers: { "Retry-After": "600" },
        },
    });
    await page.goto("/staff/forgot-password");
    await page.getByLabel("Work email").fill("anyone@example.test");
    await page.getByRole("button", { name: "Send reset link" }).click();

    await expect(page.getByText("Try again in 10 minutes.")).toBeVisible();
});

test("sign-in checks the password rule before sending", async ({ page }) => {
    const sent = await fakeBackend(page, {});
    await page.goto("/staff/login");
    await page.getByLabel("Work email").fill("desk@example.test");
    await page.getByLabel("Password", { exact: true }).fill("1234567");
    await page.getByRole("button", { name: "Sign in" }).click();

    await expect(page.getByText("Use 8 to 64 characters.")).toBeVisible();
    expect(sent.has("/auth/sign-in")).toBe(false);
});
```

These tests prove what the pages do. They do not prove the backend answers this way: the manual checks below do that.

## Common mistakes

- **Reading the token with `useSearchParams()`.** It sees only the part after `?`. The token is after `#`, so read `window.location.hash`.
- **Reading or checking the token when the page opens.** A mail scanner opens links before the person does. The Part 4 decisions say the message shows after submit, and only `POST /set-password` uses the token.
- **Putting the token in a URL you fetch**, such as `/api/v1/auth/set-password?token=...`. Then it reaches server logs. Send it in the JSON body.
- **Logging the token or the password** with `console.log`, or sending them to Sentry or PostHog. Tokens never appear in logs (invariant).
- **Counting with `value.length`.** Use `characterCount()`, or emoji passwords pass the page and fail on the server.
- **Different messages for known and unknown emails.** The backend answers `202` for every email. Keep one message on the page too.
- **Showing the "sent" message with `FormAlert`.** It is red and interrupts screen readers. Use `FormStatus`.
- **Signing the person in after the password is set.** The plan rejects it. Go to `/staff/login`.
- **Hard-coding the forgot-password limits on the page.** The page reads the wait from `Retry-After`. It does not need to know the limits.

## How to check it works

### Automated

From `frontend/`:

```powershell
pnpm lint
```

```powershell
pnpm build
```

```powershell
pnpm test:e2e e2e/auth-pages.spec.ts
```

Expect: lint and build pass with no errors. Expect 9 page tests to pass: the 4 old ones (one changed) and the 5 new ones. They need no backend.

Then, with the backend running from `main` (Part 4b merged) and `E2E_PASSWORD` set:

```powershell
pnpm test:e2e
```

Expect: every test passes, `session.spec.ts` included.

### By hand, against the real backend

Start the backend from `hotel-reservation/` with `.\mvnw.cmd spring-boot:run` and the frontend with `pnpm dev`. Open Mailpit at `http://localhost:8025`. Use Chrome with the Network tab open. The email job runs every 30 seconds, so an email can take that long to arrive.

You get 3 reset requests per email and 5 per IP every 15 minutes. Restarting the backend resets the counts.

| # | Do this | Expected result |
| --- | --- | --- |
| 1 | `/staff/login`, click "Forgot password?" | `/staff/forgot-password` |
| 2 | Submit `desk@example.test` | The "If the email matches an account" message. In Mailpit, "Reset your Esplenin password" for `desk` |
| 3 | Submit `nobody@example.test` | The same message. No new email in Mailpit |
| 4 | Open the link from the email in step 2 | `/staff/set-password`. The address ends with `#token=...` |
| 5 | In the Network tab, look at the requests made when the page opened | No request to `/set-password`, and no request carries the token |
| 6 | Type 7 characters, then type 37 copies of `é` | "Use 8 to 64 characters.", then the "too long" message. No request sent |
| 7 | Set your `E2E_PASSWORD` as the new password | `/staff/login`. The `set-password` request has the token in its body, not in its URL |
| 8 | Sign in as `desk` with that password | `/staff/front-desk` |
| 9 | Open the same link again and submit a password | "This link has expired or was already used. …" |
| 10 | Open `/staff/set-password` with no `#token=` and submit | The same message. No request sent |
| 11 | Ask for a reset link for `desk` twice, then use the first link | The dead-link message: the second link replaced the first |
| 12 | Ask for a reset link, wait 10 minutes, then submit | The dead-link message |
| 13 | Submit forgot password for one email until it is refused | The 4th request shows "Too many requests. Try again in … minutes." |
| 14 | Sign in as `desk` with a 7-character password | "Use 8 to 64 characters." under the field. No `sign-in` request |
| 15 | Run the seed command from the Part 4b guide with a new email, open the invitation from Mailpit, set a password, sign in | `/admin`. This is TC-057-02, run by hand |
| 16 | Search the backend console for the token from steps 4 and 15 | Not found |

Step 7 reuses your `E2E_PASSWORD` so the e2e tests keep working. A reset ends every session of `desk`, so sign in again in any other tab.

## Known limits

- **No "password set" notice on the sign-in page.** The plan says the page goes to `/staff/login`, and nothing more. The person sees the sign-in form.
- **A locked person can reset the password and still cannot sign in until the lock ends.** The Part 4 plan accepts this risk, and the page text does not mention it. The sign-in error already says the account may be locked. Note: the Part 4b guide's "Known limits" says Part 4c's page text should mention it. That line is wrong. The plan says the page text does not mention it.
- **The token stays in the address bar and browser history** until the person leaves the page. It works once and expires (10 minutes for a reset, 48 hours for an invitation). Removing it from the address would make a reload lose it.
- **A hand-edited token longer than 64 characters** gets `400 VALIDATION_FAILED`, so the page says "Something went wrong." A real link never does this.
- **The page tests use a fake backend.** The manual checks are the proof that the real endpoints answer as expected.

## Choices in this guide that the docs do not make

- File names: `password-rule.ts`, `password.ts`, `forgot-password-form.tsx`, and the `FormStatus` component.
- The wording of the new texts in Step 7.
- The "too long" message for a password over 72 bytes, and showing the rule's messages under the sign-in password field.
- Keeping the page tests backend-free with `page.route`.

Everything else follows the Part 4 plan and decisions: the token in the fragment, read only at submit; one dead-link message; one forgot-password message; no automatic sign-in; the length rule as the only strength hint; the same password rule at sign-in.

## When you finish

In `context/progress-tracker.md`, record Part 4c as done, with the checks you ran and the ones you did not. Then Part 4 is complete, and Part 5 (staging) is next.

## Next

`/test`, then `/review`. Merge the backend PR (Part 4b) before the frontend PR.
