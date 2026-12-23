---
name: ship
description: Check that a pushed task branch is ready to merge and write its pull request description. Also writes the changelog entry, release note, or postmortem from the real diff. Never commits, pushes, or merges. Use /commit to save work.
---

Finishing a task is more than pushing code. This skill answers two questions: is this branch ready to merge, and what should the words around it say (the pull request, the changelog, the release note, the postmortem)?

Run `/ship` once per task, after the work is committed and pushed with `/commit`. Run the writing modes when a finished change needs writing up.

## What This Skill Does Not Do

- It does not stage, commit, or push. That is `/commit`.
- It never merges, force-pushes, or deletes branches.
- It does not fix code. If it finds a problem, it reports it.
- It does not invent test results, scope numbers, dates, timelines, or causes. Anything it cannot verify is marked `[confirm]`.
- It never overwrites an existing file.

## How to Invoke

```
/ship
/ship changelog
/ship release-note [version]
/ship postmortem [incident]
```

| Mode | Output | Writes a file? |
| --- | --- | --- |
| `/ship` | Pre-merge checks and a PR draft, in chat | No |
| `/ship changelog` | An entry for `CHANGELOG.md` | Only after the developer says go |
| `/ship release-note` | `docs/releases/[version].md` | Only after the developer says go |
| `/ship postmortem` | `docs/postmortems/NN-title.md` | Only after the developer says go |

If `docs/` is a published docs site, ask where releases and postmortems should go instead.

---

# Mode 1 — `/ship` (pre-merge check and PR draft)

## Step 1 — Read the Rules

Read the pull request rules in `code-standards.md` and `ai-workflow-rules.md`: required sections, commit and title format, merge method, protected files. Read `progress-tracker.md` and `test-cases.md`. If the PR rules are missing, say so and ask the developer for the format before continuing.

## Step 2 — Know What Is Shipping

Run read-only commands:

- `git branch --show-current`
- `git log main..HEAD` for the commits on this branch
- `git diff main --stat` for the files changed
- `git status`, and compare the branch with its remote

Work out the scope numbers this branch covers from the branch name, the commit messages, the spec in `docs/specs/`, and `/trace` output if it exists. If you cannot tell, ask once.

## Step 3 — Run the Pre-Merge Checks

Mark each item **PASS**, **FAIL**, or **UNKNOWN**. UNKNOWN is never treated as PASS.

**Branch**
- The current branch is not `main`
- There are no uncommitted changes. If there are, say: "Run `/commit` first."
- There are no unpushed commits. If there are, say: "Run `/commit` first."
- The branch is up to date with `main`, or the difference is listed. If it is behind, say so. Do not rebase
- No merge conflicts with `main`
- The diff contains no secret. Show file and line only, with the value redacted. Any secret is a **FAIL**
- No protected file was modified without the developer's go

**Quality**
- Tests were run and pass. Check CI for the pushed commit if a CI tool is available, otherwise ask
- No `Must` case in `test-cases.md` for these scope items is `FAILING`, `NOT WRITTEN`, or `MANUAL-PENDING`. List any that are
- `/trace` was run and every scope item for this branch is covered
- Every acceptance criterion in the spec has evidence, or the gaps are listed. An **Assumed** spec is listed as a risk
- `/check review` was run with no open Critical issues
- If migrations are included: `/migrate check` was run
- If user-facing text changed: `/i18n-check` was run
- Documentation is in sync (`/docs-sync`), or the drift is listed
- For UI changes: screenshots exist

## Step 4 — Draft the Pull Request

**Title.** Use the project's commit format, because a squash merge uses the title as the commit message:

```
type(scope): short summary
```

**Description.** Fill only what you can verify from the diff, the commits, the tests, and the tracker. Mark anything you could not verify as `[confirm]`.

```
## Summary
[What this change does and why, in two or three sentences]

## Scope covered
[Scope item numbers, from /trace]

## Spec
[docs/specs file and its status, or "None"]

## Related issue
[Closes #n, or "None"]

## How it was tested
[Tests added, test case IDs, commands run, results]

## Database changes
[Migration files, or "None"]

## Screenshots
[Required for UI changes, or "No UI changes"]

## Docs updated
[Context files, project documentation, schema file, or "None needed"]

## Notes
[Cross-repo dependencies (which repository merges first), risks, follow-ups]
```

## Step 5 — Report

```
## Ship — [Branch Name]

### Shipping
[n] commits, [n] files, scope [numbers]

### Pre-merge checks
| Area | Item | Result | Note |
| --- | --- | --- | --- |
| [Branch/Quality] | [item] | PASS / FAIL / UNKNOWN | [reason] |

### Pull request
Title: [title]

[Description]

### Verdict
READY — all checks pass.
or
NOT READY — [n] items failed or unknown: [list]
```

## Step 6 — Let the Developer Decide

Stop after the report. Wait for the developer to:

- Fix the failed items and run `/ship` again
- Accept a risk and say go
- Ask you to open the pull request, if a tool for that is available

Only after a separate, explicit ask, open the pull request. Never merge.

After the developer squash-merges, the branch is deleted and the next task starts from an up-to-date `main`.

---

# Mode 2 — `/ship changelog`

For a finished change, or a set of merged changes since the last tag.

1. Read the existing `CHANGELOG.md` and follow its format and heading style. If it does not exist, propose a simple one (Added, Changed, Fixed, Removed) and ask before creating it.
2. Read the real diff and commits (`git log`, `git diff`) since the last release tag, or for this branch.
3. Write entries a user of the product would understand, one line each, grouped under the changelog's headings. Describe behavior, not files. Do not list internal refactors unless they change behavior.
4. Credit scope numbers or issue numbers only when they appear in the commits or the spec.
5. Show the entry in chat. Add it to `CHANGELOG.md` only after the developer says go, as the smallest edit that fits the existing format.

# Mode 3 — `/ship release-note [version]`

For a release the developer is about to cut or has just cut. Pair it with `/release`.

1. Take the version from the developer, or from `/release`'s proposed version. If neither exists, ask.
2. Collect the commits and merged PRs since the last release tag. Read the specs and `progress-tracker.md` for what each change was for.
3. Write `docs/releases/[version].md`:

```
# [Version] — [date]

## Highlights
[Two to four sentences on what matters to users]

## What's new
[User-facing features, from the real diff]

## Fixes
[User-facing bug fixes]

## Upgrade notes
[Migrations, config changes, breaking changes, order of deployment across repositories, or "None"]

## Known issues
[From progress-tracker.md Open Questions, or "None known"]
```

4. Mark anything unverified `[confirm]`. Show the draft in chat and save it only after the developer says go. Never overwrite an existing release note.

# Mode 4 — `/ship postmortem [incident]`

Blameless, factual, and written from evidence. Not for assigning fault.

1. Ask the developer for what the code and logs cannot tell you: when the problem was noticed, who or what was affected, and how it was resolved.
2. Read the evidence you can: `git log` and `git diff` around the change that caused it, the fix commit, related PRs, and any logs or error output the developer provides. Never read secret values.
3. Write `docs/postmortems/NN-short-title.md` (next free two-digit number):

```
# Postmortem NN — [Short title]

Date: [date]
Status: Draft

## Summary
[What happened, who or what was affected, for how long]

## Timeline
[Only events with a source: a commit time, a log line, or something the developer stated. Mark the rest [confirm]]

## Root cause
[The actual reason, with evidence (file:line, commit). Not a symptom]

## What went well
[...]

## What went wrong
[Process and system gaps, not people]

## Fix
[What was changed, with the commit or PR]

## Action items
| Action | Why | Owner | Due |
| --- | --- | --- | --- |
| [action] | [reason] | [name or "unassigned"] | [date or "unset"] |

## Lessons
[What to check, test, or document so it does not recur. A missing regression test goes to /test]
```

4. If the root cause is unclear, say "Root cause: unconfirmed" and list what is needed. Do not guess.
5. Show the draft in chat and save it only after the developer says go.

---

## The Standard

A branch is ready to merge when you can say what it does, which requirements it covers, and how you know it works. A release note or postmortem is ready when every claim in it traces to the diff, the tests, a log, or something the developer said. If any of those is a guess, it is not ready.
