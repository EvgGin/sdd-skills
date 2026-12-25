---
name: sdd-implement
description: Use to execute an approved tasks.md, one task at a time, writing code and its verification together. Trigger phrases include "implement this", "start building", "sdd-implement", "let's build spec 00X".
---

# SDD: Implement

Execute `specs/<NNN-slug>/tasks.md` in order.

## Steps

1. **Locate tasks.md.** If not given, ask which spec.

2. **For each unchecked task in the main list, in order** (manual checks
   come later, in step 4):
   - Implement it, respecting CLAUDE.md's architecture boundaries.
   - If the task is a test/eval task, run it against the implementation from
     the immediately preceding task.
   - If the task is an eval, record the run in `specs/<NNN-slug>/eval-results.md`
     (format below), using the sample size and threshold from plan.md.
   - A task is only checked off in `tasks.md` if:
     - it's an implementation task with no paired test, eval or manual
       check left unchecked, or
     - it's a test/eval task that passed.
   - An implementation task whose only verification is a manual check stays
     unchecked until that check passes. Keep going with the next task. If a
     later task depends on it, say so in the report and add
     `(depends on pending M1)` to that task in tasks.md.
   - If a test fails or an eval falls below its threshold, fix the
     implementation and re-run — do not check the task off and move on.
   - After 3 failed fix attempts on the same check, stop. Leave the task
     unchecked, add `(blocked: <reason>)` to it in tasks.md, tell me what you
     tried and what you think is wrong, and wait. Don't skip to the next
     task. This applies in whole-flow mode too.
   - Never make a check pass by changing the check: don't delete, skip or
     weaken a test or eval, and don't lower its threshold or sample size.
     If a test or eval itself looks wrong, stop and ask; changing it is a
     plan amendment, not part of implementing.
   - If a task turns out to need something outside CLAUDE.md's locked
     decisions, stop and flag it rather than working around it.

3. **After each task (or small batch), report** what was done and its
   verification result, so I can interrupt if something looks wrong.
   List any change to a test or eval separately from the implementation
   changes, and add each one to `specs/<NNN-slug>/verification-changes.md`
   (format below).

4. **When every automated task is done, hand over the manual checks.** If
   tasks.md has a `## Manual checks` list, stop and give me all of them at
   once: for each, the exact steps and expected result. Then wait.
   - When I report results, record each one in `eval-results.md` and check
     off the passed manual checks and the tasks they verify.
   - If one fails, fix the implementation, re-run the automated tests and
     evals the fix touches, then ask me to repeat that manual check.
     Re-verify any task marked as depending on it too.
   - Never run part of a manual check yourself and report it as passed.

5. **When all tasks and manual checks are checked, do one final
   verification.** It closes the spec:
   - Run the full test suite and every eval in plan.md, and record the eval
     runs in `eval-results.md`.
   - If anything fails, fix it (the 3-attempt limit applies) and repeat the
     full run. If the fix touches something a manual check covers, ask me to
     repeat that check first.
   - Re-read spec.md. For every functional requirement and success criterion,
     name the test, eval or manual check that covers it and its latest
     result. If one has no passing check, say so.
   - The spec is complete only if the last full run passed on the final code
     and nothing in spec.md is left without a passing check.

6. **Summarize** what was built and point to any Open Questions from spec.md
   or plan.md that are still unresolved.

## eval-results.md format

```markdown
# Eval results: <Feature Name>

| Date | Eval | Sample size | Threshold | Score | Result | Notes |
|---|---|---|---|---|---|---|
| YYYY-MM-DD | E1: <eval name from plan.md> | 20 | ≥95% | 97% | pass | <what was tested, anything odd> |
| YYYY-MM-DD | M1 (manual): <check name from plan.md> | manual | expected result | what I saw | fail | <bug found, fix, re-run date> |
```

- Add a new row for every run, including failed ones. Never overwrite or
  delete earlier rows: the history of failures is part of the evidence.
- The threshold must match plan.md. If it seems wrong, stop and ask; changing
  it is a plan amendment, not something to adjust here.

## verification-changes.md format

```markdown
# Verification changes: <Feature Name>

| Date | Check | Change | Why | Approved |
|---|---|---|---|---|
| YYYY-MM-DD | T7: <test name> / E1: <eval name> | <what changed: assertion, threshold, sample size, removed> | <why the check was wrong> | yes, YYYY-MM-DD |
```

- Create the file only when the first change happens. Add a row for every
  change; never edit or delete earlier rows.
- A change to a threshold or sample size also updates plan.md.

## Spec amendment rule
If implementation shows that spec.md is wrong or incomplete, stop. Propose
the change; once I approve it, update spec.md, add a dated line under its
`## Changelog` (e.g. `- YYYY-MM-DD: requirement 3 changed: <what and why> (found during
implement)`), update plan.md and tasks.md if they're affected, then continue.

## Notes
- Use one session per spec. If this session already worked on a different
  spec, tell me and suggest a new session before continuing. The spec files
  carry the context.
- This is the only phase that writes production code — specify/plan/tasks
  never do.
- Never mark an implementation task complete before its paired test, eval
  or manual check passes. That pairing is what keeps this agentic engineering instead
  of vibe coding with extra steps.
