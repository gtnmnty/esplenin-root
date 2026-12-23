---
name: recover
description: When something is failing, throwing, or behaving wrong, diagnose what type of failure it is before responding. Targeted fix with a reproduced root cause and a regression test, hard reset, or full rethink. The right response depends on the right diagnosis.
---

Not every problem is a bug. Not every bug needs debugging.

When something goes wrong with AI-assisted development, the instinct is to keep prompting: describe the problem, ask for a fix, get another broken version, ask again. The session gets longer. The context gets polluted. The code gets worse.

The problem is not knowing what type of failure you are dealing with. This skill diagnoses the failure first, then prescribes the response. Those are two separate steps and they cannot be swapped.

Run it anytime something is failing, throwing, or behaving wrong, whether or not a feature is mid-build.

## What This Skill Does Not Do

- It does not change code before the root cause is stated and the developer confirms the fix.
- It does not write the regression test itself. It hands the test to `/test`.
- It does not weaken or delete an existing test to make a failure go away.
- It does not keep trying fixes after two wrong diagnoses. It re-classifies the failure.

## How to Invoke

```
/recover [short description of the problem]
```

If no description is given, start at Step 1.

---

## Step 1 — Describe What Went Wrong

Listen before doing anything else. Ask:

```
Describe what is wrong. Be specific:
- What did you expect to happen?
- What happened instead?
- How many times have you tried to fix it already?
```

The number of fix attempts matters. It tells you whether this is a fresh problem or a session that has already gone wrong.

---

## Step 2 — Identify the Failure Mode

### Failure Mode 1 — A specific thing is broken

**Signs:**
- The problem is isolated: one component, one function, one route
- The rest of the project works
- This is the first or second attempt at fixing it
- The error or wrong behaviour is clear and specific

**It means:** a normal bug with a root cause that can be found and fixed precisely.
**Response:** targeted fix, Step 3A.

### Failure Mode 2 — The session has gone wrong

**Signs:**
- Multiple fix attempts made things worse or created new problems
- Fixes are patching fixes
- The session is full of failed attempts
- It is no longer clear what the original problem was

**It means:** the context is polluted. More prompting compounds the damage. The feature needs rebuilding in a clean context.
**Response:** hard reset, Step 3B.

### Failure Mode 3 — The foundation is wrong

**Signs:**
- The code runs but produces fundamentally wrong behaviour
- The build confidently misunderstands a core requirement, library API, or architectural pattern
- The implementation itself is wrong, not just buggy
- Fixing pieces will not help because the approach is incorrect

**It means:** this is not a debugging problem. The approach must be reconsidered before more code is written.
**Response:** rethink, Step 3C.

Tell the developer which mode it is before proceeding:

```
This looks like Failure Mode [1/2/3] — [name].

[One sentence explaining why.]

Here is how we handle this:
```

---

## Step 3A — Targeted Fix

For Failure Mode 1. Work in this order. Do not skip ahead.

### 1. Reproduce it

Get the exact error message or wrong behaviour, the file or function where it happens, and the steps or input that trigger it. Reproduce it by running the failing command, request, or test. If it cannot be reproduced, say so. Do not guess a fix for a problem you cannot see.

### 2. Narrow it

Read only the code that is directly relevant. Find the smallest input, the last working version, or the first point where the actual value differs from the expected one. Use `git log` and `git diff` to see what changed recently.

### 3. Form and test hypotheses

State one hypothesis at a time, and the evidence that would prove or disprove it. Check the evidence. Do not stack guesses.

### 4. State the root cause

A root cause is the actual reason the problem exists, not a symptom of it.

```
Root cause: [specific explanation of why this is happening]

This is different from the symptom because: [explanation]

Evidence: [file:line, log output, or test result]
```

### 5. Propose the fix

Describe the fix that addresses the root cause. Not a workaround. Not a patch on top of broken code.

```
Fix: [what needs to change and why]

This resolves the root cause because: [explanation]

Other places with the same flaw: [file:line, or "none found"]
```

Wait for the developer to confirm before changing anything.

### 6. Prove it and lock it in

After the fix, rerun the reproduction. Then hand a regression test to `/test`:

```
Regression test needed for /test:
- Behavior that broke: [description]
- Input or steps that triggered it: [description]
- Expected result: [description]
- Scope item or case ID it belongs to: [number or "none"]
```

A bug fixed without a test comes back.

### If the fix does not work

Stop. Do not suggest another fix immediately. The root cause diagnosis was probably wrong, so diagnose again from Step 1 of 3A.

If two diagnoses have both been wrong, this is probably Failure Mode 2 or 3. Re-evaluate and say so.

---

## Step 3B — Hard Reset

For Failure Mode 2.

```
This session has gone too far in the wrong direction
to recover by patching. The right move is a clean start.

This is not a failure. It is the correct response
to a polluted context. A fresh session with clear intent
will be faster than continuing here.
```

Before the session ends, extract what is worth keeping: what the feature was supposed to do, which parts of the current code are actually correct, what was learned about what does not work, and what the next session should avoid.

```
## Reset Note — [Feature Name]

### What we were building
[Original feature description, with the spec file if one exists]

### What went wrong
[Honest summary of how the session went off track]

### What to avoid next time
[Specific approaches or patterns that did not work]

### Starting point for next session
[Where to begin fresh: what to keep, what to discard]
```

Next steps for the developer:

1. Save the reset note, or run `/remember save`
2. End this session completely
3. Start a fresh session
4. Run `/remember restore` if a memory file exists
5. Approach the feature again with the reset note as context

Do not continue in this session.

---

## Step 3C — Rethink

For Failure Mode 3.

### Name the wrong assumption

```
The core issue is not a bug. It is a wrong assumption:

Assumed: [what was assumed]
Reality: [what is actually true]

This means the current implementation cannot be fixed
by patching. The approach needs to change.
```

### Propose the correct approach

```
Correct approach: [description]

Key difference from current approach: [explanation]

What needs to be discarded: [what cannot be salvaged]
What can be kept: [what is still valid]
```

If the wrong assumption lives in a spec in `docs/specs/`, say which one and send the developer to `/architect` to revise it. Do not rebuild on a spec that is wrong.

### Do not start rebuilding immediately

Present the analysis and wait for confirmation.

```
Does this diagnosis match your understanding?

If yes, we can start fresh with the correct approach.
If no, tell me what I am getting wrong.
```

Only after the developer confirms does any rebuilding begin.

---

## The Principle

The worst thing you can do when something is broken is keep doing the same thing faster.

Diagnose first. Respond correctly. Reproduce before you theorize, find the root cause before you fix, and leave a test behind so it stays fixed.
