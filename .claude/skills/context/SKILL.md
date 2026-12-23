---
name: context
description: Read the real project and write the context files every other skill depends on (project-overview, architecture, code-standards, ui-context, ai-workflow-rules, progress-tracker, test-cases). Fills only what is missing, uses evidence from the project, and never overwrites a file that is already filled in. Run it before /kickoff.
---

Every skill in this workflow reads the same context files. If they are blank, wrong, or full of template text, every later skill works from a guess. This skill writes them from what the project actually contains.

Run it first on an existing project, or after the stack is chosen and the project is scaffolded on a new one. Then run `/kickoff` to check the result.

This skill writes context. To audit code for security and quality, use `/code-audit`.

## What This Skill Does Not Do

- It does not change source code, dependencies, configuration, or git state.
- It does not overwrite a context file that is already filled in. Changes to filled files go through `/docs-sync`.
- It does not invent facts. Every statement comes from a file, a command, or the developer. Where none exists, it writes `[TBD]` and records an open question.
- It does not read secret values. For environment files, it reads variable names only, and prefers `.env.example`.
- It does not decide design questions. If the stack or a key decision is unmade, it sends the developer to `/architect`.

## How to Invoke

```
/context
```

If the project is a monorepo, ask which workspace to cover and write that workspace's files in its own folder.

---

## Step 1 — Find What Exists

Look for the seven files in the project root, then `context/`, then `docs/`:

- `project-overview.md`
- `architecture.md`
- `code-standards.md`
- `ui-context.md` (skip if the project has no UI)
- `ai-workflow-rules.md`
- `progress-tracker.md`
- `test-cases.md`

Sort each one into: **missing**, **template only** (placeholders such as `[e.g.`, `[Project Name]`, `[Feature`, `[Rule`), **partly filled**, or **filled**.

- Missing and template-only files are written in full.
- Partly filled files get only their empty sections filled. Existing text is kept word for word.
- Filled files are left alone and listed as skipped.

If the files are split across several folders, say so. New files go in `context/` unless the project already uses another folder.

## Step 2 — Read the Real Project

Read only what you need, using read-only commands:

- **Stack and versions:** `pom.xml`, `package.json`, `requirements.txt`, build files, lockfile names (not contents)
- **Structure:** the folder tree, entry points, module or package layout, route and controller folders
- **Commands:** scripts in `package.json`, Maven or Gradle tasks, Makefile, README setup steps
- **Data and auth:** migration folder and tool, schema file, how authentication and roles are implemented
- **Tests:** test folders, framework, config, any coverage setting
- **Git conventions:** `git log` for commit format, `git branch -a` for branch naming, any PR template in `.github/`
- **CI and deploy:** workflow files and deployment config, names only
- **UI:** styling approach, design tokens, shared components, layout patterns
- **i18n:** supported languages and where translation files live
- **Existing docs:** README, the project documentation, a numbered scope list if one exists

If there is almost no code yet, the project is greenfield. Ask the developer for the stack and the key decisions, or send them to `/architect`, instead of guessing.

## Step 3 — Show the Plan

Before writing anything, show what you will do:

```
## Context Plan

| File | State | Action | Main sources |
| --- | --- | --- | --- |
| [file] | missing / template / partly filled / filled | write / fill gaps / skip | [files and commands] |

Open questions I could not answer from the project:
- [question]

Where the files will go: [folder]
```

Wait for the developer to say go. If they answer an open question, use the answer. Do not write files before this confirmation.

## Step 4 — Write the Files

Write in plain, short statements. No bracketed prompts, no example text left behind. Anything unknown is `[TBD]` and appears under Open Questions in `progress-tracker.md`.

**`project-overview.md`**
- What the product is and who uses it
- Features and scope, in and out. If the project has a numbered scope list, point to it. Do not invent scope numbers
- Supported languages, user roles, success criteria if stated anywhere

**`architecture.md`**
- Stack with exact versions
- Modules and their responsibilities, folder layout
- Storage model, authentication and authorization model, external services
- **Invariants:** at least three rules the code must never break, each backed by evidence in the code or stated by the developer. If you can find fewer than three, ask the developer for the rest. Do not make them up

**`code-standards.md`**
- Naming, file organization, error handling, validation, response objects
- Git rules: branch types and naming, commit format, forbidden words
- Pull request rules: required sections, title format, merge method
- Testing rules: framework, where tests live, coverage targets (as set in the project, or `[TBD]`)

**`ui-context.md`** (only if there is a UI)
- Design tokens, component library, layout patterns, spacing and color rules
- Where hardcoded values are and are not allowed

**`ai-workflow-rules.md`**
- Protected files (ask the developer to confirm the list, including the schema file)
- Commands to build, run, test, and migrate
- A folder-to-feature table if the project has one
- The skills in this workflow and the order they run in

**`progress-tracker.md`**
- Current Goal and at least one Next Up item (ask the developer if you cannot tell)
- Completed, In Progress, Architecture Decisions (with reasons), Open Questions

**`test-cases.md`**
- A table grouped by feature, with these columns: `ID | Scope | Case | Priority | Status`
- ID format `TC-[scope]-[nn]`. Statuses: `NOT WRITTEN`, `PASSING`, `FAILING`, `MANUAL-PENDING`. Priorities: `Must`, `Should`, `Could`
- A `Last updated: [date]` line at the top
- Cases for the first feature in Next Up if its scope is clear. Otherwise leave the table empty with only the header and say so. Never add fake placeholder rows
- If the developer already has a template for this file, use it instead of this layout

## Step 5 — Check Your Own Work

Before replying, confirm:

- No source, config, or dependency file was changed
- No existing filled file was overwritten
- No placeholder text remains (`[e.g.`, `[Project Name]`, `[Feature`, `[Rule`, `[Role]`, `[folder]`)
- Every `[TBD]` is listed under Open Questions in `progress-tracker.md`
- `architecture.md` lists at least three invariants
- No secret or credential value was copied anywhere
- Statements in different files agree (stack, commands, folders)

## Step 6 — Reply

```
Context written → [folder]

Written: [files]
Filled gaps: [files]
Skipped (already filled): [files]
Open questions: [n]

Next: review the files, then run /kickoff.
```

If you could not answer something important, say what it is and who needs to decide.

## The Standard

A new session that reads only these files should know what the project is, how it is built, how to run it, what must never break, what is done, and what is next. If it would have to guess any of that, a file is wrong or missing.
