---
name: sdd-implement
description: Use to execute an approved tasks.md, one task at a time, writing code and its verification together. Trigger phrases include "implement this", "start building", "sdd-implement", "let's build spec 00X".
---

# SDD: Implement

Execute `specs/<NNN-slug>/tasks.md` in order.

## Steps

1. **Locate tasks.md.** If not given, ask which spec.

2. **For each unchecked task, in order:**
   - Implement it, respecting CLAUDE.md's architecture boundaries.
   - If the task is a test/eval task, run it against the implementation from
     the immediately preceding task.
   - If the task is an eval, record the run in `specs/<NNN-slug>/eval-results.md`
     (format below), using the sample size and threshold from plan.md.
   - A task is only checked off in `tasks.md` if:
     - it's an implementation task with no paired test/eval task left
       unchecked, or
     - it's a test/eval task that passed.
   - If a test fails or an eval falls below its threshold, fix the
     implementation and re-run — do not check the task off and move on.
   - If a task turns out to need something outside CLAUDE.md's locked
     decisions, stop and flag it rather than working around it.

3. **After each task (or small batch), report** what was done and its
   verification result, so I can interrupt if something looks wrong.

4. **When all tasks are checked**, summarize what was built and point to
   any Open Questions from spec.md or plan.md that are still unresolved.

## eval-results.md format

```markdown
# Eval results: <Feature Name>

| Date | Eval | Sample size | Threshold | Score | Result | Notes |
|---|---|---|---|---|---|---|
| YYYY-MM-DD | E1: <eval name from plan.md> | 20 | ≥95% | 97% | pass | <what was tested, anything odd> |
```

- Add a new row for every run, including failed ones. Never overwrite or
  delete earlier rows: the history of failures is part of the evidence.
- The threshold must match plan.md. If it seems wrong, stop and ask; changing
  it is a plan amendment, not something to adjust here.

## Spec amendment rule
If implementation shows that spec.md is wrong or incomplete, stop. Propose
the change; once I approve it, update spec.md, add a dated line under its
`## Changelog` (e.g. `- YYYY-MM-DD: requirement 3 changed: <what and why> (found during
implement)`), update plan.md and tasks.md if they're affected, then continue.

## Notes
- This is the only phase that writes production code — specify/plan/tasks
  never do.
- Never mark an implementation task complete before its paired test/eval
  task passes. That pairing is what keeps this agentic engineering instead
  of vibe coding with extra steps.
