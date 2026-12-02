# Guide: Phase 0 Part 3b, frontend base

Branch: `feature/frontend-base` in `frontend/`. Do this before Part 3c.

Code blocks that start with a file path, such as `app/page.tsx`, are the full contents of that file.

## Goal

The home page shows the brand name, one line of text and a "Staff sign in" link. It uses the project's colors, fonts and translation files, and is ready for forms and data fetching.

## Concepts you need

**Design token**: a named value, such as `--bg-base`, that stands for a color or size.
Why you need it: changing a color once changes it everywhere.

**shadcn/ui**: a tool that copies ready-made components into `components/ui/`.
Why you need it: 3c needs a button, input, label and card. Step 4 changes their corner sizes once. After that, change their look by passing `className`.

**next-intl**: a library that reads page text from a file by key.
Why you need it: all text must be translatable. For now there is only English, and the URL has no language part.

**TanStack Query**: a library that fetches server data and remembers it.
Why you need it: 3c uses it to ask who is signed in.

**Server and client components**: a server component runs on the server. A client component starts with `"use client"` and can use clicks and browser features.
Why you need it: the project uses server components unless a page needs the browser.

## Before you start

1. Read `frontend/AGENTS.md`.
2. Read these two guides in `frontend/node_modules/next/dist/docs/01-app/01-getting-started/`: `11-css.md` and `13-fonts.md`.
3. Make sure `git status` is clean. Then run:

```powershell
git switch main
```

```powershell
git pull
```

```powershell
git switch -c feature/frontend-base
```

Run every command in this guide from `frontend/`.

This project uses 4 spaces per indent. Long Tailwind class strings are split into several `"... " +` lines, so each line stays short.

**Known problem on `main`**: on 2026-12-02, `pnpm audit --audit-level=high` already failed there, because ESLint uses an unsafe `cross-spawn` version. CI runs this check, so it would fail on your pull request too. Fix it first, on its own `chore/...` branch. This command moves it to a safe version and leaves `package.json` unchanged:

```powershell
pnpm update cross-spawn --depth Infinity
```

After that branch is merged, run `git pull` on `main` and create `feature/frontend-base`.

## Steps

### Step 1: Allow the install to finish

What to do: replace `pnpm-workspace.yaml` with this.

Why: pnpm blocks packages from running install scripts until you decide. Two new packages have such scripts. With no decision, `pnpm add` fails with `ERR_PNPM_IGNORED_BUILDS`. Here `false` means "do not run the script".

```yaml pnpm-workspace.yaml
allowBuilds:
  sharp: false
  unrs-resolver: false
  "@parcel/watcher": false
  "@swc/core": false
```

### Step 2: Install the libraries

```powershell
pnpm add next-intl@4.16.2 @tanstack/react-query@5.108.4 react-hook-form@7.92.0 @hookform/resolvers@7.0.10 zod@4.6.7
```

Why: next-intl is for text, and TanStack Query is for data. React Hook Form and Zod are for forms. `@hookform/resolvers` connects those last two.

### Step 3: Add shadcn/ui and four components

```powershell
pnpm dlx shadcn@4.23.1 init -d
```

```powershell
pnpm dlx shadcn@4.23.1 add button input label card -y
```

What you should see: four files in `components/ui/`, plus `components.json` and `lib/utils.ts`.

Why: the command also rewrites `app/globals.css` and `app/layout.tsx` with its own grey colors and the Geist font. Steps 5 and 8 replace them, so do this step first. Check both files again after any later `init`.

You can ignore `lib/utils.ts`; it only passes along a helper called `cn`.

Pin the six packages that `init` added to exact versions, like the other main dependencies. Dependabot proposes updates later.

```powershell
pnpm add --save-exact @base-ui/react@1.9.0 class-variance-authority@0.7.1 cn@0.5.2 lucide-react@1.85.0 shadcn@4.23.1 tw-animate-css@1.4.0
```

The installed versions do not change. Only the `^` signs in `package.json` go away.

If `init` stops halfway, delete `components.json` before you run it again. Otherwise, the second run can hang.

### Step 4: Match the components to the project sizes

What to do: make these changes in `components/ui/`. Then reformat each file with 4 spaces, splitting long class strings with `+`, as in `button.tsx`.

Why: the shadcn components come with their own corner sizes. `ui-context.md` proposes 0.5rem for small elements and 1rem for cards. The gold `link` button style also breaks the rule against gold text on cream.

You are allowed to edit these files here, by the owner's decision on 2026-12-02. The generated code still carries the old sizes, so a later `shadcn add ... --overwrite` brings them back.

| File | Find | Replace with |
| --- | --- | --- |
| `button.tsx` | `rounded-lg` in the base string, and `in-data-[slot=button-group]:rounded-lg` (4 places) | `rounded-sm` and `in-data-[slot=button-group]:rounded-sm` |
| `button.tsx` | `link: "text-primary ...` | `link: "text-foreground ...` |
| `button.tsx` | `hover:bg-destructive/20` in `destructive` (the first one, not `dark:`) | `hover:bg-destructive/15` |
| `input.tsx` | `rounded-lg` | `rounded-sm` |
| `card.tsx` | `rounded-xl`, `rounded-t-xl`, `rounded-b-xl` (5 places) | `rounded-md`, `rounded-t-md`, `rounded-b-md` |

After this, pages do not need `rounded-sm` or `rounded-md` on these components.

### Step 5: Add the color, font and radius tokens

What to do: create `app/tokens.css`. Then replace `app/globals.css`.

Why: `tokens.css` is the only file allowed to contain hex colors. `globals.css` links those tokens to the names shadcn components use.

```css app/tokens.css
/* The only file with hex colors. Source: context/ui-context.md */
:root {
    --bg-base: #FCF7F0;
    --bg-surface: #FDFDFD;
    --text-primary: #1F2A44;
    --text-muted: #6B6C70;
    --accent-primary: #C6A75E;
    --accent-primary-foreground: #1F2A44;
    --bg-inverse: #1F2A44;
    --border-default: #E8DCC8;
    --state-error: #A64044;
    --state-success: #2A6151;

    --status-green: #2A6151;
    --status-yellow: #C6A75E;
    --status-red: #A64044;
    --status-blue: #AAB1C5;
    --status-grey: #77787B;

    --palette-deep-green: #0A3B25;
    --palette-laurel-green: #B2B7AA;
    --palette-tuscan-gold: #D8C2A4;
    --palette-warm-beige: #E8DCC8;
    --palette-space-indigo: #222648;
    --palette-faded-copper: #8C7B5E;
    --palette-khaki-beige: #BFAF92;
    --palette-olive-bark: #675B1F;
    --palette-dark-coffee: #3D2523;
    --palette-lime-moss: #A9B03F;
    --palette-night-bordeaux: #490214;
}
```

```css app/globals.css
@import "tailwindcss";
@import "tw-animate-css";
@import "shadcn/tailwind.css";
@import "./tokens.css";

/* Dark styles need a .dark class, which nothing sets, so the site stays light. */
@custom-variant dark (&:is(.dark *));

:root {
    --background: var(--bg-base);
    --foreground: var(--text-primary);
    --card: var(--bg-surface);
    --card-foreground: var(--text-primary);
    --primary: var(--accent-primary);
    --primary-foreground: var(--accent-primary-foreground);
    --secondary: var(--bg-inverse);
    --secondary-foreground: var(--bg-surface);
    --muted: var(--border-default);
    --muted-foreground: var(--text-muted);
    --destructive: var(--state-error);
    --border: var(--border-default);
    --input: var(--text-muted);
    --ring: var(--text-primary);
}

@theme inline {
    --color-background: var(--background);
    --color-foreground: var(--foreground);
    --color-card: var(--card);
    --color-card-foreground: var(--card-foreground);
    --color-primary: var(--primary);
    --color-primary-foreground: var(--primary-foreground);
    --color-secondary: var(--secondary);
    --color-secondary-foreground: var(--secondary-foreground);
    --color-muted: var(--muted);
    --color-muted-foreground: var(--muted-foreground);
    --color-destructive: var(--destructive);
    --color-border: var(--border);
    --color-input: var(--input);
    --color-ring: var(--ring);

    --font-sans: var(--font-jakarta), system-ui, -apple-system, "Segoe UI", sans-serif;
    --font-display: var(--font-cormorant), system-ui, -apple-system, "Segoe UI", sans-serif;
    --font-heading: var(--font-cormorant), system-ui, -apple-system, "Segoe UI", sans-serif;
    --font-mono: var(--font-jetbrains), system-ui, -apple-system, "Segoe UI", sans-serif;

    --radius-sm: 0.5rem;
    --radius-md: 1rem;
    --radius-lg: 1.5rem;
}

@layer base {
    * {
        @apply border-border outline-ring;
    }
    html {
        @apply font-sans;
    }
    body {
        @apply bg-background text-foreground;
    }
}
```

`ui-context.md` calls the radius values proposed, not confirmed. Input borders use `--text-muted` because beige is hard to see on white. Confirm both choices in review.

The Japanese and Chinese fonts are left out on purpose. They load only for those languages, which come later.

### Step 6: Set up next-intl

What to do: create these three files. Then replace `next.config.ts`.

Why: `request.ts` fixes the language to English, so no URL part is needed. `global.d.ts` makes TypeScript reject a misspelled text key. The new `headers()` section adds basic security headers to every page. It stops other sites from showing a staff page in a hidden frame. A full Content Security Policy is planned later, and needs its own tests.

```json messages/en.json
{
    "Common": {
        "brand": "Esplenin"
    },
    "Landing": {
        "line": "Our new website is on its way.",
        "staffSignIn": "Staff sign in"
    }
}
```

The landing line is placeholder text. Replace it with your own.

```ts i18n/request.ts
import { getRequestConfig } from "next-intl/server";
import messages from "../messages/en.json";

export default getRequestConfig(async () => ({
    locale: "en",
    timeZone: "UTC",
    messages,
}));
```

```ts global.d.ts
import type messages from "./messages/en.json";

declare module "next-intl" {
    interface AppConfig {
        Locale: "en";
        Messages: typeof messages;
    }
}
```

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
};

export default createNextIntlPlugin()(nextConfig);
```

### Step 7: Add the query provider

Why: `useState` keeps one `QueryClient` for the life of the page. `retry: false` shows errors at once. This matters in 3c, where 3 silent retries would delay the redirect to sign-in.

```tsx app/providers.tsx
"use client";

import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { useState, type ReactNode } from "react";

export function Providers({ children }: { children: ReactNode }) {
    const [client] = useState(
        () => new QueryClient({ defaultOptions: { queries: { retry: false } } }),
    );
    return <QueryClientProvider client={client}>{children}</QueryClientProvider>;
}
```

### Step 8: Replace the layout and home page

Why: the layout loads the fonts and both providers once for all pages. JetBrains Mono has `preload: false` because nothing uses it yet. It still loads when a page needs it. `next/font/google` downloads fonts during the build, so visitors' browsers never contact Google.

```tsx app/layout.tsx
import type { Metadata } from "next";
import { NextIntlClientProvider } from "next-intl";
import { getLocale, getTranslations } from "next-intl/server";
import {
    Cormorant_Garamond,
    JetBrains_Mono,
    Plus_Jakarta_Sans,
} from "next/font/google";
import { Providers } from "./providers";
import "./globals.css";

const jakarta = Plus_Jakarta_Sans({
    variable: "--font-jakarta",
    subsets: ["latin", "latin-ext"],
});

const cormorant = Cormorant_Garamond({
    variable: "--font-cormorant",
    subsets: ["latin", "latin-ext"],
});

const jetbrains = JetBrains_Mono({
    variable: "--font-jetbrains",
    subsets: ["latin", "latin-ext"],
    preload: false,
});

export async function generateMetadata(): Promise<Metadata> {
    const t = await getTranslations("Common");
    return { title: t("brand") };
}

export default async function RootLayout({ children }: LayoutProps<"/">) {
    return (
        <html
            lang={await getLocale()}
            className={`${jakarta.variable} ${cormorant.variable} ${jetbrains.variable} h-full antialiased`}
        >
            <body className="flex min-h-full flex-col">
                <NextIntlClientProvider>
                    <Providers>{children}</Providers>
                </NextIntlClientProvider>
            </body>
        </html>
    );
}
```

```tsx app/page.tsx
import { useTranslations } from "next-intl";
import Link from "next/link";

export default function Home() {
    const common = useTranslations("Common");
    const t = useTranslations("Landing");

    return (
        <main className="flex flex-1 flex-col items-center justify-center gap-6 p-6 text-center">
            <h1 className="font-display text-5xl">{common("brand")}</h1>
            <p className="text-muted-foreground">{t("line")}</p>
            <Link href="/staff/login" className="underline underline-offset-4">
                {t("staffSignIn")}
            </Link>
        </main>
    );
}
```

### Step 9: Remove the old sample images

What to do: delete `file.svg`, `globe.svg`, `next.svg`, `vercel.svg` and `window.svg` from `public/`.

Why: they belong to the `create-next-app` page you just replaced.

### Step 10: Replace the README

What to do: replace `README.md` with a short description of this project: the requirements (Node 24, pnpm 12.16.1), the four commands in this guide, and where colors, text and components live.

Why: the old README describes the starter app, the Geist font and npm, yarn and bun.

### Step 11: Stage everything

```powershell
git add -A
```

```powershell
git status
```

Why: staging only some files can leave `package.json` without a package that a staged file imports. That would break CI. Check that no `.env` file is listed. All four are ignored by `.gitignore`.

## Common mistakes

- **Adding PostCSS**: the Next.js CSS guide suggests it. This project already runs Tailwind through `@tailwindcss/turbopack`, so leave that alone.
- **Writing text inside a component**: put it in `messages/en.json` instead.
- **Editing `components/ui/` again**: Step 4 is the only planned edit. For anything else, pass `className`.
- **Re-running `shadcn add ... --overwrite`**: it brings back the old corner sizes and the gold link style. Repeat Step 4.
- **Pasting only part of a file**: if `init` changed a file, paste the whole guide version again.
- **Naming a font variable `--font-sans`**: that name is the Tailwind token. Use `--font-jakarta`, as above, or it refers to itself.
- **Forgetting new color names**: a component you add later may need a name that is missing here, such as `--popover`. Link it to a token in `globals.css`.
- **Being surprised by `AGENTS.md`**: `pnpm dev` adds instructions to this file. Its own note says to commit them.
- **Adding a test tool**: you decided not to add Playwright in this part.

## How to test it

### Automatic checks

| Check | Expected result |
| --- | --- |
| `pnpm lint` | No errors |
| `pnpm build` | Finishes; the list of pages includes `/` |
| `pnpm audit --audit-level=high` | No high or critical problems, once the `cross-spawn` fix is in |

The CI job runs the same three checks. The build needs internet access to download the fonts.

### Color check

This should print nothing. It looks for hex colors outside `tokens.css`.

```powershell
git grep -nE --untracked "#[0-9a-fA-F]{3,8}\b" -- app components features lib ":!app/tokens.css"
```

### Browser checks

Run `pnpm dev` and open `http://localhost:3000`.

| # | Do this | Expected result |
| --- | --- | --- |
| 1 | Look at the page | Brand name, one line and a "Staff sign in" link on a cream background |
| 2 | Look at the browser tab | It says "Esplenin" |
| 3 | Press Tab | The link shows a clear focus outline |
| 4 | Make the window 375 px wide | No sideways scrolling |
| 5 | Set the computer to dark mode | The page stays light |
| 6 | Inspect the `html` tag | It has `lang="en"` |
| 7 | Reload with the Network tab open | No request to a Google address |
| 8 | Open the Console | No errors |
| 9 | Click "Staff sign in" | A 404 page. This is expected until 3c |
| 10 | Run `curl -I http://localhost:3000` | The answer lists `x-content-type-options: nosniff`, `referrer-policy: no-referrer` and a `content-security-policy` with `frame-ancestors 'none'`, and no `x-powered-by` |

### Translation check

1. Change `t("line")` to `t("lin")` in `app/page.tsx`.
2. Run `pnpm build`. It should fail with a type error.
3. Change it back.

## Next

Run `/review`. After the merge, update `context/progress-tracker.md`, then start the 3c guide.
