---
name: docs-sync
description: After a change, find where the documentation, the scope, and the spec statuses no longer match the code, report the drift with evidence, and apply small edits only after approval. Never edits protected documents without an explicit go.
---

Docs that lie are worse than no docs. The next session, human or AI, will trust them. This skill finds where the code and the documents have drifted apart, and keeps the scope and spec statuses honest.

Run it after a feature is reviewed, as the last step around merge, or whenever a decision changed during building.

## What This Skill Does Not Do

- It does not change code to match the docs. If the docs are right and the code is wrong, that is a bug, and it is reported as one.
- It does not edit protected documents (for example the database schema file) without an explicit go from the developer for that specific document.
- It does not rewrite documents. Edits are small and targeted.
- It does not mark a scope item or spec as done on a guess. Status changes need evidence.

## How to Invoke

```
/docs-sync
```

---

## Step 1 — Find What Changed

Use `git diff main` and `git log` to list what changed on this branch: new modules, endpoints, tables, settings, dependencies, folders, UI tokens, and rules.

Read the specs in `docs/specs/` for this branch's features, the scope items they cover, and `progress-tracker.md` for decisions made along the way.

## Step 2 — Compare Against Each Document

Check each document for statements that are now false, missing, or out of date.

| Document | Check |
| --- | --- |
| `architecture.md` | Stack and versions, module boundaries, storage model, auth model, invariants |
| `code-standards.md` | Conventions the new code introduced or broke, folder layout |
| `ui-context.md` | New tokens, components, layout patterns, hardcoded values |
| `project-overview.md` | Features, scope, success criteria |
| `ai-workflow-rules.md` | Protected files, commands, checklists |
| `progress-tracker.md` | Completed work, next up, open questions, decisions with reasons |
| Project documentation | Scope items, business rules, defaults, status flows |
| Scope item statuses | Is each item marked done, in progress, or not started in line with the code and tests? |
| `docs/specs/` | Does each spec's status match reality? Does the built behavior still match its acceptance criteria and decisions? |
| `test-cases.md` | Do case statuses and `Last updated` match the latest tests? |
| Schema file | Tables, columns, constraints versus the migrations |

Rules:

- Evidence only. Point to the code line and the document line that disagree.
- If you cannot tell whether the document or the code is right, mark it **Unclear** and ask.
- A behavior the code has and no document mentions is **Undocumented**.
- A statement in a document the code no longer follows is **Stale**.

Spec status rules:

- **Ratified** to **Implemented** only when every acceptance criterion has evidence in the code and a passing test, or the developer says so. List any criterion without evidence.
- An **Assumed** spec stays Assumed until `/architect` ratifies it. Report it as a reminder, not as drift.
- If the code now contradicts a decision in a spec, report it as **Stale** and ask whether the spec or the code is right. Never edit a spec's decisions on your own.

## Step 3 — Report

```
## Docs Sync — [Branch or Feature]

### Drift found
| Document | Section | Problem | Evidence | Type |
| --- | --- | --- | --- | --- |
| [file] | [heading] | [what is wrong] | [code file:line vs doc line] | STALE / UNDOCUMENTED / UNCLEAR |

### Scope and spec status
| Item | Recorded status | What the evidence shows | Proposed status |
| --- | --- | --- | --- |
| [scope number or spec file] | [status] | [evidence] | [status] |

### Protected documents
[Drift in documents that need an explicit go, listed separately]

### Possible code bugs
[Places where the document looks right and the code looks wrong]

### Summary
[X] drift items in [Y] documents. [n] status changes proposed.
```

If there is no drift, say: "No drift found. Documents match the code."

## Step 4 — Wait for Approval

Stop after the report. Ask the developer which items to apply. Do not edit anything yet.

## Step 5 — Apply Approved Edits

For each approved item:

- Make the smallest edit that fixes it. Do not reword unrelated text.
- Keep each document's existing format.
- Record decisions that affect design in `progress-tracker.md` under Architecture Decisions, with the reason.
- Update Completed, In Progress, and Next Up in `progress-tracker.md`.
- Update scope item statuses and spec statuses only as approved.
- Edit protected documents only if the developer said go for that specific document.

Then list exactly what changed:

```
Updated:
- [file] — [section] — [what changed]
```

## The Standard

A fresh reader who has only the documents should describe the system exactly as the code behaves, and should know which scope items are done and which are not. Where they cannot, the documents are wrong, and this skill finds where.
