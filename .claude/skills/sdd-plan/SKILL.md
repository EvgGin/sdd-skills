---
name: sdd-plan
description: Use after a spec.md exists and has been reviewed, to turn it into a technical plan, including how it will be verified. Trigger phrases include "plan this", "write the plan", "sdd-plan", "let's plan spec 00X".
---

# SDD: Plan

Turn an approved `specs/<NNN-slug>/spec.md` into `specs/<NNN-slug>/plan.md`.
This phase captures **how** — technical approach — and **how we'll know it's
correct**, constrained by CLAUDE.md's locked decisions.

## Steps

1. **Locate the spec.** If a spec number/slug wasn't given, ask which one
   (list `specs/*/spec.md` that don't yet have a `plan.md`).

2. **Read `specs/<NNN-slug>/spec.md` and CLAUDE.md's locked decisions
   and architecture boundaries.** The plan must not contradict either. If a
   requirement seems to need something outside the locked stack, stop and
   flag it explicitly instead of quietly deciding.

3. **Write `specs/<NNN-slug>/plan.md`** using this template:

```markdown
# Plan: <Feature Name>

## Approach
2-4 sentences: the technical strategy, in plain language.

## Files touched
- `path/to/file.ts` — new | modified — what changes and why

## Data / interfaces
Any new types, API routes, DB schema, events, or message shapes this introduces.

## Test/Eval Strategy
For each functional requirement in spec.md, state how it will be verified.
Split into the two kinds the requirement needs:
- **Tests** (deterministic — checked by code): unit/integration tests for
  things with a defined correct output (e.g. "a discount code can be applied
  only once per order" → apply the same code twice and assert the total
  changes only once).
- **Evals** (non-deterministic — checked by rubric/inspection): anything
  involving LLM output quality or judgment calls (e.g. "summaries keep every
  action item" → run the summarizer on N sample meeting notes and score each
  against a labeled checklist of action items).
  Every eval states its **sample size, scoring method and pass threshold**
  here, before implementation (e.g. "N=20, pass if ≥95% of action items are
  kept").
- **Manual checks** (human — run by me, not by the agent): anything a test
  runner can't reach, like the running app, a clean install, or how
  something looks (e.g. "a bad API key shows a readable error" → launch the
  app with a bad key, read the message, fix the key, send again). Each check
  lists exact steps and the expected result.
Every functional requirement from spec.md must map to at least one test,
eval or manual check here. If one doesn't, that's a gap — surface it, don't skip it.

## Sequencing notes
Anything that must happen in a specific order — feeds into sdd-tasks.

## Risks / open questions
Anything uncertain enough that it might need a spec amendment.
```

4. **Stop.** Summarize the approach in 2-3 sentences and wait for my review.
   Do not proceed to `sdd-tasks` automatically.

## Spec amendment rule
If planning shows that spec.md is wrong or incomplete (a requirement can't be
met, conflicts with another, or is missing), stop. Propose the change; once I
approve it, update spec.md, add a dated line under its `## Changelog`
(e.g. `- YYYY-MM-DD: requirement 3 changed: <what and why> (found during plan)`), then
continue. Never plan around a wrong spec silently.

## Notes
- If the plan would violate an architecture boundary from CLAUDE.md, do not
  "fix it quietly" — say so and propose the compliant alternative.
- Prefer the smallest plan that satisfies every functional requirement.
- Prefer tests, then evals. A manual check is only for what truly can't be
  automated; it never replaces a test that could be written.
- Eval thresholds are set here, before any results exist. They are never set
  or lowered after seeing a score; changing one is a plan amendment I approve.
- The Test/Eval Strategy section is what `sdd-tasks` will convert into
  concrete checkable tasks — write it precisely enough that tasks can be
  derived without re-interpreting the spec.
