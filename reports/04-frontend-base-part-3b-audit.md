# Audit Report — Frontend Base (Phase 0 Part 3b)

Audited folder: `frontend/` (branch `feature/frontend-base`, uncommitted changes included)
Date: 2026-12-02
Files reviewed: 26 (all project files except the lockfile contents and the icon)

Checks run during the audit: `pnpm lint` passed, `pnpm build` passed, and `pnpm audit` found no known vulnerabilities. No hex or `oklch` colors were found in `app/`, `components/` or `lib/` outside `app/tokens.css`. The browser checks were done by the owner and were not repeated.

Not reported: the "Staff sign in" link leads to a 404 page until Part 3c, as planned.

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

### M-1 — Some changes are staged and others are not

- **Category:** Functionality
- **Location:** `package.json` lines 14-29; `app/providers.tsx` line 3; `app/globals.css` lines 1-62
- **Status:** Confirmed
- **Problem:** The staged `providers.tsx` imports `@tanstack/react-query`, but the staged `package.json` does not list it. The staged `globals.css` is still the old one. The component files are not staged at all. Committing only what is staged would break the CI build. The working files themselves are fine, so this is Medium.
- **How to fix it:**
  1. In `frontend/`, run `git add -A`.
  2. Run `git status` and check that nothing is listed as unstaged and no `.env` file is listed. All four `.env` files are ignored by `.gitignore` today.
  3. Commit.

### M-2 — Pages have no security headers

- **Category:** Security
- **Location:** `next.config.ts` lines 4-18
- **Status:** Unconfirmed — the project documents require CSP, HSTS, no-sniff and `Referrer-Policy: no-referrer`, but do not say whether they also cover the frontend pages. Vercel's own headers could not be checked.
- **Problem:** The backend sets these headers on API answers only. Nothing sets them on the pages, so another site could show the sign-in page in a hidden frame and trick staff into clicking. No form exists yet, so this is Medium, not High. Fix it before the sign-in page is deployed.
- **How to fix it:**
  1. Decide whether these headers belong in 3c or Part 5.
  2. Add the headers below.
  3. Plan the full CSP separately. Next.js uses inline scripts, so a strict policy needs its own design and tests.
- **Solution:**

  Before:
  ```ts
  partialPrefetching: true,
  turbopack: {
  ```
  After:
  ```ts
  partialPrefetching: true,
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
  ```

## Low

### L-1 — Component corners do not use the project sizes

- **Category:** Functionality
- **Location:** `components/ui/button.tsx` line 6; `components/ui/input.tsx` line 11; `components/ui/card.tsx` line 14; `app/globals.css` lines 47-49
- **Status:** Confirmed
- **Problem:** Buttons and inputs use `rounded-lg`, which is now 1.5rem. `ui-context.md` proposes 0.5rem for small UI. Cards use `rounded-xl`, which the project does not define, instead of 1rem. Nothing uses these components yet, and the sizes are not confirmed, so this is Low.
- **How to fix it:**
  1. Do not edit `components/ui/`.
  2. Pass `className="rounded-sm"` to buttons and inputs, and `className="rounded-md"` to cards. The 3c guide already does this, except for icon and small button sizes, which it does not use.

### L-2 — The "link" button style breaks the contrast rule

- **Category:** Functionality
- **Location:** `components/ui/button.tsx` line 19; `app/globals.css` line 14
- **Status:** Confirmed
- **Problem:** `variant="link"` uses `text-primary`, which is gold. `ui-context.md` forbids gold text on cream or white because it is hard to read. Nothing uses this style yet.
- **How to fix it:**
  1. Do not use `variant="link"`.
  2. Use a `Link` with `underline underline-offset-4`, as `app/page.tsx` line 12 does.

### L-3 — Every page preloads two fonts that the home page does not need

- **Category:** Functionality
- **Location:** `app/layout.tsx` lines 12-25
- **Status:** Confirmed — by the Next.js font guide, which says `preload` is on by default. The download size was not measured.
- **Problem:** All three fonts are preloaded on every page. JetBrains Mono is not used by any component. The Latin Extended letters are also preloaded, although English rarely needs them.
- **How to fix it:**
  1. Turn off preloading for JetBrains Mono. It still loads when a page uses it.
  2. Keep both letter sets, because French needs them later.
- **Solution:**

  Before:
  ```tsx
  const jetbrains = JetBrains_Mono({
      variable: "--font-jetbrains",
      subsets: ["latin", "latin-ext"],
  });
  ```
  After:
  ```tsx
  const jetbrains = JetBrains_Mono({
      variable: "--font-jetbrains",
      subsets: ["latin", "latin-ext"],
      preload: false,
  });
  ```

### L-4 — Small formatting problems

- **Category:** Readability
- **Location:** `app/providers.tsx` lines 1-10; `i18n/request.ts` lines 1-8; `app/layout.tsx` lines 5-44; `global.d.ts` lines 4-7; `app/tokens.css` lines 3-30; `messages/en.json` lines 2-8
- **Status:** Confirmed
- **Problem:** Some files use 4 spaces and others use 2. Some lines miss a semicolon. In `providers.tsx` line 10, the spaces around `{children}` also add two stray blank text pieces to every page.
- **How to fix it:**
  1. Use 2 spaces and semicolons, as in `app/page.tsx` and `next.config.ts`.
  2. Remove the spaces around `{children}`.
- **Solution:**

  Before:
  ```tsx
  return <QueryClientProvider client={client}> {children} </QueryClientProvider>;
  ```
  After:
  ```tsx
  return <QueryClientProvider client={client}>{children}</QueryClientProvider>;
  ```

### L-5 — The README and dependency versions are out of step

- **Category:** Maintainability
- **Location:** `README.md` lines 5-21; `package.json` lines 15, 18-20, 26-27
- **Status:** Confirmed
- **Problem:** The README still describes the starter app, the Geist font, and npm, yarn and bun. The project uses pnpm and other fonts. Also, the six packages that shadcn added use `^` ranges, while the other main dependencies have exact versions. The lockfile still fixes the installed versions, so this is Low.
- **How to fix it:**
  1. Replace the README with the project's own `pnpm` commands.
  2. Decide whether all main dependencies should have exact versions. If so, run `pnpm add --save-exact` with the six packages at their installed versions. Never edit the lockfile by hand.

## Top Priorities
1. M-1 — committing only the staged files would break CI.
2. M-2 — decide where page security headers go before the sign-in page is deployed.
3. L-4 — a quick fix that also removes stray blank text from every page.
