# Audit Report — Frontend Sign-in (Phase 0 Part 3c)

Audited folder: `frontend/` (branch `feature/auth-sign-in`, uncommitted changes)
Date: 2026-12-02
Files reviewed: 14

Paths below start from `frontend/`. The backend sign-in code was read for context but not audited. M-1, M-2 and L-1 to L-4 were reproduced in headless Chrome with a throwaway database. A small relay delayed or blocked backend answers where needed. The code fixes were type-checked on a copy. They were not run in a browser.

## Summary

| Severity | Count |
| --- | --- |
| Critical | 0 |
| High | 0 |
| Medium | 2 |
| Low | 5 |
| **Total** | 7 |

## Critical

None found

## High

None found

## Medium

### M-1 — A new sign-in can end up in the previous person's session

- **Category:** Security
- **Location:** `features/auth/session.ts` lines 27-34; `features/auth/sign-in-form.tsx` lines 53-56; `lib/api.ts` lines 54-63
- **Status:** Confirmed
- **Problem:** When the sign-in page opens, it may refresh an old session. Sign-in does not wait for that refresh. If the refresh answer arrives last, its cookies replace the new person's cookies.

  In the test, a receptionist's session was refreshing while a supervisor signed in. The screen showed the supervisor, but the cookies belonged to the receptionist. After a reload, the page showed the receptionist. Until then, anything the supervisor did would count as the receptionist's work. This can happen on a shared front-desk computer.

  `cancelQueries` (line 55) does not help, because it does not stop the request already sent.

  This is Medium, not High, because the old session must still be valid and its refresh must be slower than the person signing in. The test used a 9-second delay.
- **How to fix it:**
  1. Make sign-in and sign-out use the same lock as refresh, so they run one at a time.
  2. Repeat the test: delay the refresh answer, sign in as someone else, then reload.
  3. Separately, check the backend. The refresh cookie is sent only to `/api/v1/auth/session`, so `POST /auth/sign-in` never receives it. If the access cookie has also expired, sign-in cannot end the old session. With the lock, a successful refresh restores the access cookie first, so sign-in can end it.
- **Solution:**

  Before (`lib/api.ts`):
  ```ts
  const CSRF_COOKIE = "__Host-XSRF-TOKEN";
  ```
  ```ts
              return await navigator.locks.request("session-refresh", refresh);
  ```
  After:
  ```ts
  const CSRF_COOKIE = "__Host-XSRF-TOKEN";
  // Anything that changes the session cookies holds this lock.
  export const SESSION_LOCK = "session-refresh";
  ```
  ```ts
              return await navigator.locks.request(SESSION_LOCK, refresh);
  ```

  Before (`features/auth/session.ts`):
  ```ts
  import { api } from "@/lib/api";
  ```
  ```ts
      return employeeSchema.parse(await api("/auth/sign-in", { method: "POST", body }));
  }

  export function signOut() {
      return api("/auth/session/sign-out", { method: "POST" });
  }
  ```
  After:
  ```ts
  import { api, SESSION_LOCK } from "@/lib/api";
  ```
  ```ts
      return navigator.locks.request(SESSION_LOCK, async () =>
          employeeSchema.parse(await api("/auth/sign-in", { method: "POST", body })),
      );
  }

  export function signOut() {
      return navigator.locks.request(SESSION_LOCK, () =>
          api("/auth/session/sign-out", { method: "POST" }),
      );
  }
  ```

  This cannot lock itself: `api` asks for the lock only on an `UNAUTHENTICATED` answer, and these two endpoints are open to signed-out callers and do not return it.

### M-2 — Reloading during a refresh signs the person out

- **Category:** Functionality
- **Location:** `lib/api.ts` lines 46-63
- **Status:** Confirmed
- **Problem:** Each refresh token works once. If the page reloads after the backend uses the token but before the answer arrives, the browser keeps the old token. The next page sends it again. The backend treats that as a stolen token and ends the session.

  In the test, reloading during a delayed refresh led to the sign-in page with a 401, and the database showed no active session left. The lock does not help, because the browser releases it when the page closes.

  This is Medium because the person only has to sign in again. But it can happen to anyone on a slow connection, and each case looks like a security event.
- **How to fix it:**
  1. The owner chose "no grace window" on 2026-12-01, so this needs an owner decision. A frontend change alone cannot fully fix it.
  2. Option A: accept it and record it in `context/progress-tracker.md` as a known limit.
  3. Option B: let the backend accept the last used token for a few seconds. This weakens detection of stolen tokens for that time.

## Low

### L-1 — A short backend failure hides a page that already loaded

- **Category:** Functionality
- **Location:** `features/auth/role-page.tsx` lines 34-43
- **Status:** Confirmed
- **Problem:** The page checks the account again whenever the window gets focus. If that check fails once, the whole page is replaced with "We could not load your account", even though the data is already there. In the test, one 503 answer did this. It is Low now because the page has no work to lose. It becomes serious once these pages hold forms.
- **How to fix it:**
  1. Show the error page only when there is no data.
- **Solution:**

  Before:
  ```tsx
      if (me.error && !signedOut) {
  ```
  After:
  ```tsx
      if (me.error && !signedOut && !me.data) {
  ```

### L-2 — Keyboard focus is lost after a failed sign-in

- **Category:** Functionality
- **Location:** `features/auth/sign-in-form.tsx` lines 57-60 and 98
- **Status:** Confirmed
- **Problem:** The button is disabled while sending. If the person pressed it with the keyboard, focus jumps to the page body and they must tab through the page again. In the test, focus moved from `BUTTON` to `BODY`.
- **How to fix it:**
  1. After an error, move focus to the password field, which was just emptied.
- **Solution:**

  Before:
  ```tsx
              setError(messageFor(e));
          }
      }
  ```
  After:
  ```tsx
              setError(messageFor(e));
              form.setFocus("password");
          }
      }
  ```

### L-3 — A password made only of spaces gets the wrong message

- **Category:** Functionality
- **Location:** `features/auth/sign-in-form.tsx` lines 16-20
- **Status:** Confirmed
- **Problem:** The comment says the limits match the backend, but the backend also refuses blank passwords (`@NotBlank`). The form sends them, gets a 400, and shows "Something went wrong. Try again."
- **How to fix it:**
  1. Refuse a blank password in the form. Do not trim it, because spaces may be part of a real password.
- **Solution:**

  Before:
  ```ts
      password: z.string().min(1, "passwordRequired").max(64, "tooLong"),
  ```
  After:
  ```ts
      password: z
          .string()
          .max(64, "tooLong")
          .refine((value) => value.trim() !== "", "passwordRequired"),
  ```

### L-4 — Every page has the same title

- **Category:** Functionality
- **Location:** `app/staff/login/page.tsx` lines 1-5; `app/staff/front-desk/page.tsx` lines 1-5; `app/staff/supervisor/page.tsx` lines 1-5; `app/staff/manager/page.tsx` lines 1-5; `app/admin/page.tsx` lines 1-5
- **Status:** Confirmed — by reading all five files and checking the sign-in page in the browser
- **Problem:** All five pages are titled "Esplenin". Screen-reader users and people with many tabs cannot tell them apart. WCAG 2.4.2 asks for titles that describe the page.
- **How to fix it:**
  1. Add a title to each page, as `app/layout.tsx` already does. The sign-in page is below.
  2. For the role pages, use `getTranslations("Staff")` and the matching key, such as `t("roles.MANAGER")`.
- **Solution:**

  Before (`app/staff/login/page.tsx`):
  ```tsx
  import { useTranslations } from "next-intl";
  ```
  ```tsx
  export default function SignInPage() {
  ```
  After:
  ```tsx
  import type { Metadata } from "next";
  import { useTranslations } from "next-intl";
  import { getTranslations } from "next-intl/server";
  ```
  ```tsx
  export async function generateMetadata(): Promise<Metadata> {
      const t = await getTranslations("SignIn");
      return { title: t("title") };
  }

  export default function SignInPage() {
  ```

### L-5 — The session rules have no automatic tests

- **Category:** Maintainability
- **Location:** `lib/api.ts` lines 46-74; `package.json` scripts
- **Status:** Confirmed
- **Problem:** Refresh, the CSRF header and redirects are checked only by hand. Every later feature will use `lib/api.ts`, so a mistake there could sign everyone out without any check failing. It is Low because the missing test runner is already a known gap in the project.
- **How to fix it:**
  1. Decide when to install Playwright, which `context/test-cases.md` already names.
  2. Start with four tests: one refresh across two tabs, M-1, sign-out, and the redirect for another role's page.

## Top Priorities

1. M-1 — one person's actions could be recorded under another person's account.
2. M-2 — needs an owner decision: accept it, or add a short grace window.
3. L-1 — one-line fix, and best done before these pages hold forms.
4. L-2 — one-line fix for keyboard users.
