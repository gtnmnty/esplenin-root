# Audit Report — Frontend Base Security

Audited folder: `frontend/` (Part 3b, all changes staged, not committed)
Date: 2026-12-02
Files reviewed: 27 (the lockfile was checked with tools, and the icon was skipped)

No exploitable vulnerability was found. All six fixes from audit 05 are in place and staged.

| Check | Result |
| --- | --- |
| Known weak packages (`pnpm audit`) | None |
| Package signatures | 660 packages verified |
| Package sources | All from the normal npm registry |
| Real `.env` values in tracked files | None. The only match is a header name, which is not a secret |
| Real `.env` values in files sent to the browser | None |
| `.env` files in Git history | Only `.env.example` |
| Common secret patterns in tracked files and history | None |
| Unsafe HTML, `eval` or browser storage in our code | None |
| Source maps sent to the browser | None |
| Reading `/.env`, `/.git/config` or `/package.json` from the running site | 404 for all |
| Making the image tool fetch an internal address | Refused (400) |
| Redirecting to another site with `//evil.example/` | Not possible. It stays on our site |

`react` and `react-dom` 19.3.1 are available; 19.3.0 is installed. No known weakness was found in 19.3.0, so this is not counted as an issue.

Not tested: the Vercel deployment, and sign-in, which does not exist yet.

## Summary

| Severity | Count |
| --- | --- |
| Critical | 0 |
| High | 0 |
| Medium | 0 |
| Low | 4 |
| **Total** | 4 |

## Critical
None found

## High
None found

## Medium
None found

## Low

### L-1 — Two page protections are still missing

- **Category:** Security
- **Location:** `next.config.ts` lines 11-22
- **Status:** Unconfirmed — Vercel may add HSTS itself, and the live site could not be checked.
- **Problem:** The project rules ask for HSTS, which makes browsers always use HTTPS. The app does not send it. The content policy (CSP) only blocks framing and does not limit which scripts can run. It is Low because nothing is deployed and our code has no unsafe HTML.
- **How to fix it:**
  1. Once staging exists, check whether its answers include `Strict-Transport-Security`. Add it if missing.
  2. Plan a script policy before guest forms and payment pages go live. The pages use inline scripts, so a simple strict policy would break them.

### L-2 — AI feedback reporting is turned on

- **Category:** Data leak
- **Location:** `next.config.ts` lines 5-7
- **Status:** Confirmed — by the Next.js `agentFeedback` guide. No report was sent during this audit.
- **Problem:** This experimental option came with the starter app. It tells AI coding tools to prepare problem reports for the makers of Next.js. The guide says you review them, and that code and secrets must be left out. Still, the project does not need it.
- **How to fix it:**
  1. Remove the option, unless you want to send reports.
  2. If `AGENTS.md` has a `nextjs-agent-feedback` block, remove that block only. It has none now.
  3. Update the same block in the 3b and 3c guides.
- **Solution:**

  Before:
  ```ts
  const nextConfig: NextConfig = {
      experimental: {
          agentFeedback: true,
      },
      cacheComponents: true,
  ```
  After:
  ```ts
  const nextConfig: NextConfig = {
      cacheComponents: true,
  ```

### L-3 — CI tools are not fixed to an exact version

- **Category:** Security
- **Location:** `.github/workflows/ci.yml` lines 10-12
- **Status:** Confirmed
- **Problem:** CI uses labels such as `@v7`, and their owners can move a label to different code. If one were hacked, CI would run the bad code. It is Low because the job has read-only access and uses no secrets.
- **How to fix it:**
  1. Replace each label with the full commit ID of the release you trust, from its official repository.
  2. Keep the version in a comment. The weekly Dependabot check already covers these tools.

### L-4 — A developer tool is listed as a production package

- **Category:** Security
- **Location:** `package.json` lines 26-27; `app/globals.css` lines 2-3
- **Status:** Confirmed
- **Problem:** `shadcn` is a command-line tool that brings in many other packages, such as `undici`, `execa` and `ts-morph`. The app uses only one CSS file from it, and only during the build. `tw-animate-css` is also needed only during the build. None of the tool's code was imported by our code, so this is Low.
- **How to fix it:**
  1. Run the command below in `frontend/`.
  2. Run `pnpm build` again. The build still needs both packages, so install development packages wherever you build.
- **Solution:**

  ```powershell
  pnpm add -D --save-exact shadcn@4.23.1 tw-animate-css@1.4.0
  ```

## Top Priorities
1. L-2 — a quick removal of something the project does not need.
2. L-4 — one command makes the production package list smaller.
3. L-1 — check HSTS when staging exists.
4. L-3 — fix the CI tool versions.
