# Audit Report — Frontend Base Recheck (Phase 0 Part 3b)

Audited folder: `frontend/` (files created or changed for the 3b guide, uncommitted)
Date: 2026-12-02
Files reviewed: 18 (the lockfile contents were skipped)

All 10 guide files are in place. Seven match the guide's code, apart from a missing last line break in some. The other three differ only in formatting (see L-3).

Results from audit 04:

| Old issue | Result now |
| --- | --- |
| M-1, partial staging | Back again, with newer edits (see L-1) |
| M-2, security headers | Fixed. All three headers appear on the home page and on the 404 page |
| L-1, corner sizes | Fixed |
| L-2, gold link style | Fixed |
| L-3, font preloading | Fixed. JetBrains Mono is no longer preloaded |
| L-4, formatting | Partly fixed. The stray spaces are gone (see L-3) |
| L-5, README and versions | Fixed |

Checks run: `pnpm lint` and `pnpm build` passed. `pnpm audit` found no known vulnerabilities. The lockfile matches `package.json`. No hex or `oklch` colors were found outside `app/tokens.css`. Splitting the component class strings lost no classes. Only the planned ones changed.

## Summary

| Severity | Count |
| --- | --- |
| Critical | 0 |
| High | 0 |
| Medium | 0 |
| Low | 6 |
| **Total** | 6 |

## Critical
None found

## High
None found

## Medium
None found

## Low

### L-1 — The latest fixes are not staged

- **Category:** Functionality
- **Location:** `README.md` lines 1-42; `package.json` lines 15-27; `app/layout.tsx` line 25; `components/ui/button.tsx` lines 7 and 43
- **Status:** Confirmed
- **Problem:** Git has older staged copies of several files. A commit now would leave out the corner, link, font, README and exact-version fixes. It is Low because the working files are correct.
- **How to fix it:**
  1. Fix any other issues you want from this report first.
  2. In `frontend/`, run `git add -A`.
  3. Run `git status`. Check that nothing is left unstaged and no `.env` file is listed.

### L-2 — Project rules still forbid the component edits

- **Category:** Maintainability
- **Location:** `components/ui/button.tsx` line 7; `components/ui/input.tsx` line 11; `components/ui/card.tsx` line 15
- **Status:** Confirmed
- **Problem:** The owner approved these edits. However, `CLAUDE.md` (lines 118 and 134), `context/ai-workflow-rules.md` (line 45) and `context/code-standards.md` (line 95) still forbid them. Someone may undo the edits, or run the shadcn command with `--overwrite`.
- **How to fix it:**
  1. Add the approved exception to those three files.
  2. Say that Step 4 of the 3b guide must be repeated after any overwrite.

### L-3 — Formatting still differs between files

- **Category:** Readability
- **Location:** `app/providers.tsx` lines 1-8; `i18n/request.ts` lines 1-8; `app/layout.tsx` lines 39-43; `components/ui/button.tsx` lines 85-89
- **Status:** Confirmed
- **Problem:** Some lines miss a semicolon or the spaces inside `{ }`. The tags in the layout are not indented inside their parents. The `Button` parameters are indented 20 spaces instead of 4.
- **How to fix it:**
  1. Paste the guide's versions of `providers.tsx`, `request.ts` and `layout.tsx`.
  2. Change the `Button` parameters as shown.
- **Solution:**

  Before:
  ```tsx
  function Button({
                      className,
                      variant = "default",
                      size = "default",
                      ...props
                  }: ButtonPrimitive.Props & VariantProps<typeof buttonVariants>) {
  ```
  After:
  ```tsx
  function Button({
      className,
      variant = "default",
      size = "default",
      ...props
  }: ButtonPrimitive.Props & VariantProps<typeof buttonVariants>) {
  ```

### L-4 — The "destructive" button is hard to read on hover

- **Category:** Functionality
- **Location:** `components/ui/button.tsx` line 37
- **Status:** Confirmed
- **Problem:** On hover, the red text has a calculated contrast of 4.27:1 on cream and 4.45:1 on white. The WCAG AA rule needs 4.5:1. Without hover it passes. Nothing uses this style yet.
- **How to fix it:**
  1. Before the style is first used, make the hover background lighter.
  2. Calculate the contrast again.
- **Solution:**

  Before:
  ```tsx
  "bg-destructive/10 text-destructive hover:bg-destructive/20 " +
  ```
  After (calculated contrast must be rechecked):
  ```tsx
  "bg-destructive/10 text-destructive hover:bg-destructive/15 " +
  ```

### L-5 — The link's focus outline may be too faint

- **Category:** Functionality
- **Location:** `app/globals.css` line 54; `app/page.tsx` line 12
- **Status:** Unconfirmed — the outline was not measured in a browser, and browsers may draw it differently.
- **Problem:** The outline uses navy at half strength. Its calculated contrast on cream is 2.97:1, and WCAG asks for 3:1. The home page link depends on this outline.
- **How to fix it:**
  1. Use the full-strength color.
  2. Press Tab on the home page and check the outline.
- **Solution:**

  Before:
  ```css
  @apply border-border outline-ring/50;
  ```
  After:
  ```css
  @apply border-border outline-ring;
  ```

### L-6 — Pages announce that they run on Next.js

- **Category:** Security
- **Location:** `next.config.ts` lines 4-30
- **Status:** Confirmed
- **Problem:** The page answer includes `X-Powered-By: Next.js`. This gives attackers a small hint. It is not a weakness by itself.
- **How to fix it:**
  1. Turn the header off with the Next.js setting for it.
- **Solution:**

  Before:
  ```ts
  partialPrefetching: true,
  async headers() {
  ```
  After:
  ```ts
  partialPrefetching: true,
  poweredByHeader: false,
  async headers() {
  ```

## Top Priorities
1. L-1 — a commit now would leave out your latest fixes.
2. L-2 — the project rules contradict the approved component edits.
3. L-5 — keyboard users rely on the focus outline.
