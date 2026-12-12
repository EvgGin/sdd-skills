---
name: sdd-tasks
description: Use after a plan.md exists and has been reviewed, to break it into an ordered, checkable task list. Trigger phrases include "break this down", "write the tasks", "sdd-tasks", "let's do tasks for spec 00X".
---

# SDD: Tasks

Turn an approved `specs/<NNN-slug>/plan.md` into `specs/<NNN-slug>/tasks.md` —
an ordered, checkable list `sdd-implement` will execute one at a time.

## Steps

1. **Locate the plan.** If not given, ask which spec (list `specs/*/plan.md`
   without a `tasks.md`).

2. **Read plan.md fully**, including its Test/Eval Strategy and Sequencing
   notes.

3. **Write `specs/<NNN-slug>/tasks.md`** as an ordered checklist:

```markdown
# Tasks: <Feature Name>

- [ ] T1: <concrete, single-purpose task>
      Verifies: <requirement # from spec.md, if applicable>
- [ ] T2: <...>

## Manual checks (run by me after all tasks above are done)
- [ ] M1: <steps and expected result from plan.md>
      Verifies: <task # and requirement # it covers>
```

   Rules for generating tasks:
   - Respect `plan.md`'s Sequencing notes for ordering.
   - Every test or eval named in the plan's Test/Eval Strategy becomes its
     own task, placed immediately after the implementation task it verifies —
     not batched at the end. Implementation and its verification travel
     together.
   - Manual checks are the one exception: they go in the separate
     `## Manual checks` list at the end, so the agent can finish all
     automated work without stopping. Each one names the task it verifies.
   - Keep tasks small enough that each is independently checkable (a single
     file or a single function, not "build the checkout flow").
   - Do not add tasks for anything not traceable to spec.md or plan.md.

4. **Stop.** Show the full task list and wait for my review before
   `sdd-implement` runs.

## Spec amendment rule
If breaking down the plan shows that spec.md is wrong or incomplete, stop.
Propose the change; once I approve it, update spec.md, add a dated line under
its `## Changelog` (e.g. `- YYYY-MM-DD: requirement 3 changed: <what and why> (found
during tasks)`), update plan.md if it's affected, then continue.

## Notes
- If a plan.md requirement has no corresponding test, eval or manual check task, that's a
  plan gap — flag it rather than silently generating an untested
  implementation task.
