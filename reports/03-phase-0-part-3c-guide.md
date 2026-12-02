# Guide: Phase 0 Part 3c, frontend sign-in

Branch: `feature/auth-sign-in` in `frontend/`. Start only after Part 3b is merged.

Code blocks that start with a file path, such as `proxy.ts`, are the full contents of that file. This project uses 4 spaces per indent.

## Goal

Staff can sign in, land on the page for their role, stay signed in, and sign out.

## Concepts you need

**Forwarding (`rewrites`)**: Next.js passes `/api/*` requests on to the backend.
Why you need it: the browser sees only one site, so the sign-in cookies work.

**Access and refresh cookies**: the access cookie lasts 15 minutes and proves who you are. The refresh cookie gets a new access cookie. JavaScript can read neither.
Why you need it: a session lasts up to 7 days, so the page must refresh it quietly.

**CSRF token**: a value that proves a request came from our own page.
Why you need it: the backend refuses any change without it. We read the `__Host-XSRF-TOKEN` cookie and send it in the `X-XSRF-TOKEN` header.

**One refresh at a time**: each refresh token works once. Sending an old one again ends the whole session.
Why you need it: two requests, or two tabs, must never send the same refresh token.

**`proxy.ts`**: code that runs before a page loads.
Why you need it: it sends visitors without an access cookie to the sign-in page. It is only a convenience. The backend does the real check.

## Before you start

1. In `frontend/node_modules/next/dist/docs/01-app/`, read `03-api-reference/03-file-conventions/proxy.md` and `03-api-reference/05-config/01-next-config-js/rewrites.md`.
2. Check that the frontend `.env` sets `BACKEND_API_URL` to `http://localhost:8081`.
3. Check that the backend `.env` has `http://localhost:3000` in `APP_CORS_ALLOWED_ORIGINS`. Without it, every POST gets a 403.
4. Start Docker. In `hotel-reservation/`, run `.\mvnw.cmd spring-boot:run`.
5. In `frontend/`, with a clean `git status`, run:

```powershell
git switch main
```

```powershell
git pull
```

```powershell
git switch -c feature/auth-sign-in
```

If Git says the branch already exists, an old one was never deleted. Check that it holds no unmerged work before you remove it.

## Steps

### Step 1: Forward `/api/*` to the backend

What to do: replace `next.config.ts`.

Why: the browser can keep calling `/api/v1/...` on the frontend's own address. The `headers()` section is the one from Part 3b. Keep it.

```ts next.config.ts
import type { NextConfig } from "next";
import createNextIntlPlugin from "next-intl/plugin";

const nextConfig: NextConfig = {
    experimental: {
        agentFeedback: true,
    },
    cacheComponents: true,
    partialPrefetching: true,
    poweredByHeader: false,
    async headers() {
        return [
            {
                source: "/:path*",
                headers: [
                    { key: "X-Content-Type-Options", value: "nosniff" },
                    { key: "Referrer-Policy", value: "no-referrer" },
                    { key: "Content-Security-Policy", value: "frame-ancestors 'none'" },
                ],
            },
        ];
    },
    turbopack: {
        rules: {
            "*.css": {
                loaders: ["@tailwindcss/turbopack"],
                as: "*.css",
            },
        },
    },
    async rewrites() {
        const backend = process.env.BACKEND_API_URL;
        // Dev only. Part 5 adds staging and production, with the client IP header.
        if (!backend || process.env.NODE_ENV !== "development") return [];
        return [{ source: "/api/:path*", destination: `${backend}/api/:path*` }];
    },
};

export default createNextIntlPlugin()(nextConfig);
```

### Step 2: Add the page text

What to do: replace `messages/en.json`. Keep your own landing line.

Why: the backend sends error codes, and the frontend turns them into text. The wrong-password message mentions a lock because the backend never says whether the account is locked.

```json messages/en.json
{
    "Common": {
        "brand": "Esplenin"
    },
    "Landing": {
        "line": "Our new website is on its way.",
        "staffSignIn": "Staff sign in"
    },
    "SignIn": {
        "title": "Staff sign in",
        "email": "Email",
        "password": "Password",
        "submit": "Sign in",
        "submitting": "Signing in…",
        "emailRequired": "Enter your email.",
        "passwordRequired": "Enter your password.",
        "tooLong": "This is too long.",
        "INVALID_CREDENTIALS": "The email or password is wrong, or the account may be locked after too many attempts.",
        "ACCOUNT_NOT_ACTIVE": "This account is not active. Contact your manager.",
        "TOO_MANY_REQUESTS": "Too many attempts. Try again in {minutes, plural, one {# minute} other {# minutes}}.",
        "UNKNOWN": "Something went wrong. Try again."
    },
    "Staff": {
        "loading": "Loading…",
        "loadFailed": "We could not load your account.",
        "retry": "Try again",
        "signOut": "Sign out",
        "signOutFailed": "Sign-out failed. Try again.",
        "roles": {
            "RECEPTIONIST": "Receptionist",
            "SUPERVISOR": "Supervisor",
            "MANAGER": "Manager",
            "SUPER_ADMIN": "Super Admin"
        }
    }
}
```

### Step 3: Write the API client

Why: one file holds the CSRF and refresh rules, so every later feature gets them for free.

- `send` adds the CSRF header to any request that is not a GET.
- `api` refreshes only when the code is `UNAUTHENTICATED`. A wrong password is also a 401, but must not refresh.
- The `refreshing` variable shares one refresh inside a tab. `navigator.locks` makes other tabs wait their turn.

```ts lib/api.ts
const CSRF_COOKIE = "__Host-XSRF-TOKEN";

let refreshing: Promise<boolean> | null = null;

export class ApiError extends Error {
    constructor(
        readonly status: number,
        readonly code: string,
        readonly retryAfterSeconds: number | null,
    ) {
        super(code);
    }
}

function readCsrf(): string | undefined {
    return document.cookie
        .split("; ")
        .find((cookie) => cookie.startsWith(`${CSRF_COOKIE}=`))
        ?.slice(CSRF_COOKIE.length + 1);
}

async function csrfToken(): Promise<string> {
    if (!readCsrf()) await fetch("/api/v1/auth/csrf");
    return readCsrf() ?? "";
}

async function send(path: string, init: RequestInit): Promise<Response> {
    const headers = new Headers(init.headers);
    if (init.body) headers.set("Content-Type", "application/json");
    if (init.method && init.method !== "GET") {
        headers.set("X-XSRF-TOKEN", await csrfToken());
    }
    return fetch(`/api/v1${path}`, { ...init, headers });
}

async function toError(response: Response): Promise<ApiError> {
    const body: unknown = await response.json().catch(() => null);
    const code =
        body && typeof body === "object" && "code" in body && typeof body.code === "string"
            ? body.code
            : "UNKNOWN";
    const retryAfter = Number(response.headers.get("Retry-After"));
    return new ApiError(response.status, code, retryAfter > 0 ? retryAfter : null);
}

async function refresh(): Promise<boolean> {
    const response = await send("/auth/session/refresh", { method: "POST" });
    if (response.ok) return true;
    if (response.status === 401) return false;
    throw await toError(response);
}

/** True: new cookies are set. False: the session is over. */
function refreshOnce(): Promise<boolean> {
    refreshing ??= (async () => {
        try {
            return await navigator.locks.request("session-refresh", refresh);
        } finally {
            refreshing = null;
        }
    })();
    return refreshing;
}

export async function api(path: string, init: RequestInit = {}): Promise<unknown> {
    let response = await send(path, init);
    if (response.status === 401) {
        const error = await toError(response);
        if (error.code !== "UNAUTHENTICATED" || !(await refreshOnce())) throw error;
        response = await send(path, init);
    }
    if (!response.ok) throw await toError(response);
    return response.status === 204 ? null : response.json();
}
```

### Step 4: Write the session functions

Why: this file holds the role addresses in one place. Zod checks the backend's answer before the app trusts it.

```ts features/auth/session.ts
import { z } from "zod";
import { api } from "@/lib/api";

const employeeSchema = z.object({
    id: z.string(),
    fullName: z.string(),
    role: z.enum(["RECEPTIONIST", "SUPERVISOR", "MANAGER", "SUPER_ADMIN"]),
    branchId: z.string().nullable(),
    preferredLocale: z.string(),
});

export type Employee = z.infer<typeof employeeSchema>;
export type Role = Employee["role"];

export const homeOf = {
    RECEPTIONIST: "/staff/front-desk",
    SUPERVISOR: "/staff/supervisor",
    MANAGER: "/staff/manager",
    SUPER_ADMIN: "/admin",
} as const satisfies Record<Role, string>;

export const meQuery = {
    queryKey: ["me"],
    queryFn: async () => employeeSchema.parse(await api("/auth/me")),
};

export async function signIn(values: { email: string; password: string }) {
    const body = JSON.stringify(values);
    return employeeSchema.parse(await api("/auth/sign-in", { method: "POST", body }));
}

export function signOut() {
    return api("/auth/session/sign-out", { method: "POST" });
}
```

### Step 5: Build the sign-in page

Why: the form first asks the backend who is signed in. This matters because the access cookie vanishes after 15 minutes. `proxy.ts` cannot see the refresh cookie, so it sends that person here. The check then refreshes the session and returns them to their page.

`method="post"` is a safety net. If someone submits before JavaScript loads, the password does not end up in the URL.

```tsx features/auth/sign-in-form.tsx
"use client";

import { zodResolver } from "@hookform/resolvers/zod";
import { useQuery, useQueryClient } from "@tanstack/react-query";
import { useTranslations } from "next-intl";
import { useRouter } from "next/navigation";
import { useEffect, useState } from "react";
import { useForm } from "react-hook-form";
import { z } from "zod";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { ApiError } from "@/lib/api";
import { homeOf, meQuery, signIn } from "./session";

// Same limits as the backend's SignInRequest.
const schema = z.object({
    email: z.string().trim().min(1, "emailRequired").max(254, "tooLong"),
    password: z.string().min(1, "passwordRequired").max(64, "tooLong"),
});
type Values = z.infer<typeof schema>;

const fieldCodes = ["emailRequired", "passwordRequired", "tooLong"] as const;
const apiCodes = ["INVALID_CREDENTIALS", "ACCOUNT_NOT_ACTIVE"] as const;

export function SignInForm() {
    const t = useTranslations("SignIn");
    const router = useRouter();
    const queryClient = useQueryClient();
    const [error, setError] = useState("");
    const me = useQuery(meQuery);
    const form = useForm<Values>({
        resolver: zodResolver(schema),
        defaultValues: { email: "", password: "" },
    });

    useEffect(() => {
        // isSuccess, not only data: after a session ends, old data stays in memory.
        if (me.isSuccess) router.replace(homeOf[me.data.role]);
    }, [me.isSuccess, me.data, router]);

    function messageFor(e: unknown): string {
        if (!(e instanceof ApiError)) return t("UNKNOWN");
        if (e.code === "TOO_MANY_REQUESTS" && e.retryAfterSeconds) {
            return t("TOO_MANY_REQUESTS", { minutes: Math.ceil(e.retryAfterSeconds / 60) });
        }
        return t(apiCodes.find((code) => code === e.code) ?? "UNKNOWN");
    }

    async function onSubmit(values: Values) {
        setError("");
        try {
            const employee = await signIn(values);
            // Stop a slow earlier check from overwriting the new sign-in.
            await queryClient.cancelQueries({ queryKey: meQuery.queryKey });
            queryClient.setQueryData(meQuery.queryKey, employee);
        } catch (e) {
            form.resetField("password");
            setError(messageFor(e));
        }
    }

    function field(name: keyof Values, type: string, autoComplete: string) {
        const code = fieldCodes.find((c) => c === form.formState.errors[name]?.message);
        return (
            <div className="flex flex-col gap-2">
                <Label htmlFor={name}>{t(name)}</Label>
                <Input
                    id={name}
                    type={type}
                    autoComplete={autoComplete}
                    aria-invalid={Boolean(code)}
                    aria-describedby={code ? `${name}-error` : undefined}
                    {...form.register(name)}
                />
                {code && (
                    <p id={`${name}-error`} className="text-sm text-destructive">
                        {t(code)}
                    </p>
                )}
            </div>
        );
    }

    const busy = form.formState.isSubmitting;
    return (
        <form
            method="post"
            noValidate
            onSubmit={form.handleSubmit(onSubmit)}
            className="flex flex-col gap-4"
        >
            {field("email", "email", "username")}
            {field("password", "password", "current-password")}
            <p role="alert" className="text-sm text-destructive">
                {error}
            </p>
            <Button type="submit" disabled={busy}>
                {busy ? t("submitting") : t("submit")}
            </Button>
        </form>
    );
}
```

```tsx app/staff/login/page.tsx
import { useTranslations } from "next-intl";
import { Card, CardContent, CardHeader } from "@/components/ui/card";
import { SignInForm } from "@/features/auth/sign-in-form";

export default function SignInPage() {
    const common = useTranslations("Common");
    const t = useTranslations("SignIn");

    return (
        <main className="flex flex-1 items-center justify-center p-6">
            <Card className="w-full max-w-sm">
                <CardHeader>
                    <p className="font-display text-3xl">{common("brand")}</p>
                    <h1>{t("title")}</h1>
                </CardHeader>
                <CardContent>
                    <SignInForm />
                </CardContent>
            </Card>
        </main>
    );
}
```

There is no "Forgot password" link yet. It comes in Part 4.

### Step 6: Build the four role pages

Why: one shared component shows the name, role and Sign out button. Each page only says which role it belongs to.

If someone opens another role's page, they go to their own. This is strict matching, decided by the owner on 2026-12-02: a Manager opening the Supervisor page also goes to the Manager page. Record the decision in `context/progress-tracker.md` when 3c lands.

```tsx features/auth/role-page.tsx
"use client";

import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { useTranslations } from "next-intl";
import { useRouter } from "next/navigation";
import { useEffect } from "react";
import { Button } from "@/components/ui/button";
import { ApiError } from "@/lib/api";
import { homeOf, meQuery, signOut, type Role } from "./session";

export function RolePage({ role }: { role: Role }) {
    const t = useTranslations("Staff");
    const router = useRouter();
    const queryClient = useQueryClient();
    const me = useQuery(meQuery);
    const leave = useMutation({
        mutationFn: signOut,
        // A full page load also clears the last person's data from memory.
        onSuccess: () => {
            queryClient.clear();
            window.location.replace("/staff/login");
        },
    });

    const signedOut = me.error instanceof ApiError && me.error.status === 401;
    const ownPage = me.data && homeOf[me.data.role];
    const target = signedOut ? "/staff/login" : ownPage;
    const wrongPage = target !== undefined && target !== homeOf[role];

    useEffect(() => {
        if (wrongPage) router.replace(target);
    }, [wrongPage, target, router]);

    if (me.error && !signedOut) {
        return (
            <main className="flex flex-col items-start gap-4 p-6">
                <p role="alert">{t("loadFailed")}</p>
                <Button onClick={() => me.refetch()}>
                    {t("retry")}
                </Button>
            </main>
        );
    }
    if (!me.data || wrongPage) return <main className="p-6">{t("loading")}</main>;

    return (
        <main className="flex flex-col items-start gap-4 p-6">
            <h1 className="text-2xl">{me.data.fullName}</h1>
            <p className="text-muted-foreground">{t(`roles.${me.data.role}`)}</p>
            <Button
                disabled={leave.isPending}
                onClick={() => leave.mutate()}
            >
                {t("signOut")}
            </Button>
            {leave.isError && <p role="alert">{t("signOutFailed")}</p>}
        </main>
    );
}
```

```tsx app/staff/front-desk/page.tsx
import { RolePage } from "@/features/auth/role-page";

export default function FrontDeskPage() {
    return <RolePage role="RECEPTIONIST" />;
}
```

```tsx app/staff/supervisor/page.tsx
import { RolePage } from "@/features/auth/role-page";

export default function SupervisorPage() {
    return <RolePage role="SUPERVISOR" />;
}
```

```tsx app/staff/manager/page.tsx
import { RolePage } from "@/features/auth/role-page";

export default function ManagerPage() {
    return <RolePage role="MANAGER" />;
}
```

```tsx app/admin/page.tsx
import { RolePage } from "@/features/auth/role-page";

export default function AdminPage() {
    return <RolePage role="SUPER_ADMIN" />;
}
```

### Step 7: Add the route guard

Why: it stops a signed-out visitor from seeing a staff page flash before the redirect. It checks only that the cookie exists. It cannot check the role, because the access token does not contain one.

```ts proxy.ts
import { NextResponse, type NextRequest } from "next/server";

export function proxy(request: NextRequest) {
    const isSignInPage = request.nextUrl.pathname === "/staff/login";
    if (isSignInPage || request.cookies.has("__Host-access")) {
        return NextResponse.next();
    }
    return NextResponse.redirect(new URL("/staff/login", request.url));
}

export const config = { matcher: ["/staff/:path*", "/admin/:path*"] };
```

## Common mistakes

- **Naming the guard `middleware.ts`**: Next.js 16 uses `proxy.ts`.
- **Refreshing on every 401**: check for the code `UNAUTHENTICATED`.
- **Saving the CSRF token in a variable**: sign-in changes it, so read the cookie each time.
- **Logging the email, password or tokens**: never do this, even while debugging.
- **Redirecting to an address taken from the URL**: an attacker could choose it. Only use `homeOf`.
- **Trusting the guard**: later endpoints still need their own backend checks.

## How to test it

### Automatic checks

`pnpm lint`, `pnpm build` and `pnpm audit --audit-level=high` must pass. Because forwarding is for dev only, use `pnpm dev` for the browser checks, not `pnpm start`.

### Create test accounts

The first real account arrives in Part 4, so add test accounts to your local database. These commands run inside the local Docker container, so they cannot reach Neon.

From `hotel-reservation/`, with the backend started once so the tables exist, open the local database:

```powershell
docker compose exec postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```

Then paste this. Replace `YOUR_TEST_PASSWORD` with a throwaway password.

```sql
\set pw 'YOUR_TEST_PASSWORD'
CREATE EXTENSION IF NOT EXISTS pgcrypto;

INSERT INTO branches (id, code, name, country_code, timezone, currency, status)
VALUES (gen_random_uuid(), 'TEST', 'Test Branch', 'PH', 'Asia/Manila', 'PHP', 'ACTIVE')
ON CONFLICT (code) DO NOTHING;

INSERT INTO employees (id, role, branch_id, full_name, email, password_hash, status)
SELECT gen_random_uuid(), v.role,
       CASE WHEN v.role = 'SUPER_ADMIN' THEN NULL
            ELSE (SELECT id FROM branches WHERE code = 'TEST') END,
       v.name, v.email, crypt(:'pw', gen_salt('bf', 12)), v.status
FROM (VALUES
  ('RECEPTIONIST', 'Test Receptionist', 'desk@example.test', 'ACTIVE'),
  ('SUPERVISOR', 'Test Supervisor', 'supervisor@example.test', 'ACTIVE'),
  ('MANAGER', 'Test Manager', 'manager@example.test', 'ACTIVE'),
  ('SUPER_ADMIN', 'Test Admin', 'admin@example.test', 'ACTIVE'),
  ('RECEPTIONIST', 'Test Suspended', 'suspended@example.test', 'SUSPENDED'),
  ('RECEPTIONIST', 'Test Lock', 'lock@example.test', 'ACTIVE')
) AS v(role, name, email, status);
```

Type `\q` to leave. You now have `desk`, `supervisor`, `manager`, `admin`, `suspended` and `lock`, all `@example.test`.

When you finish testing, remove them. Open the database the same way and paste:

```sql
DELETE FROM refresh_tokens WHERE employee_id IN
  (SELECT id FROM employees WHERE email LIKE '%@example.test');
DELETE FROM employees WHERE email LIKE '%@example.test';
DELETE FROM branches WHERE code = 'TEST';
```

The lock test leaves one entry in the audit log. That is expected: audit entries cannot be deleted.

### Sign-in checks

Run `pnpm dev`. Open `http://localhost:3000/staff/login` in Chrome, with the Network tab open.

You get 5 tries per email every 15 minutes, and correct passwords count too. To reset the count, restart the backend. A locked account stays locked for 30 minutes.

| # | Do this | Expected result |
| --- | --- | --- |
| 1 | Submit an empty form | A message under each field; no sign-in request |
| 2 | Sign in as `desk` | `/staff/front-desk` with the name and "Receptionist" |
| 3 | Sign in as `supervisor`, `manager` and `admin` in turn, signing out between | `/staff/supervisor`, `/staff/manager` and `/admin` |
| 4 | Use a wrong password | The generic message, which mentions a lock; the password field is empty |
| 5 | Use an unknown email | Exactly the same message as check 4 |
| 6 | Sign in as `suspended` with the right password | "This account is not active" |
| 7 | Use a wrong password 5 times for `lock`, then try a sixth time | "Too many attempts" with a number of minutes |
| 8 | Restart the backend, then use the right password for `lock` | The generic message from check 4, because the account is locked |
| 9 | Stop the backend and sign in | "Something went wrong" |

### Cookie and request checks

| # | Do this | Expected result |
| --- | --- | --- |
| 10 | Look at the cookies after sign-in (Application tab) | `__Host-access` and `__Secure-refresh` are HttpOnly; all three cookies are Secure and SameSite Strict |
| 11 | Look at the sign-in request | It has an `X-XSRF-TOKEN` header |
| 12 | Compare `__Host-XSRF-TOKEN` before and after sign-in | The value changed |

If SameSite shows Lax, your backend `.env` still has the old `COOKIE_SAMESITE=Lax` line.

### Session checks

| # | Do this | Expected result |
| --- | --- | --- |
| 13 | Signed out, open `/staff/front-desk` and `/admin` | Both go to `/staff/login` |
| 14 | Signed in as `desk`, open `/staff/manager` | You return to `/staff/front-desk` |
| 15 | Signed in, open `/staff/login` | You return to your own page |
| 16 | Delete only `__Host-access`, then reload | A short stop at sign-in, one refresh request, then your page |
| 17 | Open your page in two tabs. Delete `__Host-access`, then reload both quickly | Both tabs stay signed in |
| 18 | Delete `__Host-access` and `__Secure-refresh`, then reload | The sign-in page stays |
| 19 | Stay on your page, delete `__Host-access` and `__Secure-refresh`, then switch to another window and back | The sign-in page, with no flickering between pages |
| 20 | Click Sign out, then press Back | You do not see the staff page as signed in |
| 21 | Sign out in one tab, then reload the other | The sign-in page |

### Accessibility and other browsers

| # | Do this | Expected result |
| --- | --- | --- |
| 22 | Complete sign-in with only the keyboard | It works, and focus is always visible |
| 23 | Submit a wrong password with a screen reader on | The error is read aloud |
| 24 | Repeat check 2 in Firefox | Same result |
| 25 | Repeat check 2 in Safari, if you have a Mac | Safari may refuse Secure cookies on plain `http://localhost` |

For check 25, if sign-in fails, try `pnpm next dev --experimental-https`. Add `https://localhost:3000` to `APP_CORS_ALLOWED_ORIGINS` and restart the backend.

## Next

Run `/review` and `/i18n-check`. Then update `context/progress-tracker.md`. No `TC-` row changes to PASSING from these manual checks alone.
