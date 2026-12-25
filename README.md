# sdd-skills

Four Claude Code skills for spec-driven development: **specify → plan → tasks → implement**.

I built these to learn agentic development by doing it. I wanted to see how much of the coding I could hand to AI and still get code I'd trust in production, not another "I built a company last weekend" demo. So I started a project from scratch, gave the AI more of the coding step by step, and kept the decisions that matter for myself.

What helped me most was putting the effort in two places: agreeing on what to build before any code is written, and not calling anything done until it's been checked.

The main rule: every implementation task is followed right away by the test or eval that verifies it, and the agent is told not to check anything off until that verification passes.

The setup builds on ideas from Google's [The New SDLC With Vibe Coding](https://www.kaggle.com/whitepaper-the-new-SDLC-with-vibe-coding) (Osmani, Saboo, Kartakis, 2026), which is worth reading on its own.

## Where I've used it

- A private project, built from scratch to a working MVP with an earlier version of these skills: 8 specs, 5 of them with logged eval results.
- A time-boxed take-home assignment, done in whole-flow mode. I passed.

## Why try this one

There are bigger and more complete kits out there. This one is narrow on purpose:

- **Verification is the core.** Evals get a pass threshold up front, and manual checks need a human.
- **One switch between rigor and speed.** Both modes keep the same verification rules.
- **Small enough to read in ten minutes.** Four Markdown files and a template. No CLI, no installer. Copy it, read it, change it.

## What's in it

| Skill | Writes | What it's for |
|---|---|---|
| `sdd-specify` | `specs/<NNN-slug>/spec.md` | What to build and why. No implementation detail. |
| `sdd-plan` | `plan.md` | How to build it, and how each requirement will be verified. |
| `sdd-tasks` | `tasks.md` | A checklist of small tasks, each test or eval right after the task it verifies. |
| `sdd-implement` | code, `eval-results.md`, `verification-changes.md` (if any) | Works through the list, one task at a time. |

There's also a `CLAUDE.md.template`. The skills read two of its sections, **Locked decisions** and **Architecture boundaries**, so the agent doesn't re-debate your stack or quietly work around your rules.

Together, the skills and your `CLAUDE.md` are part of the agent's harness: the instructions and rules around the model that shape how it works.

## Setup

```bash
git clone https://github.com/EvgGin/sdd-skills.git
mkdir -p your-project/.claude/skills
cp -r sdd-skills/.claude/skills/sdd-* your-project/.claude/skills/
[ -e your-project/CLAUDE.md ] || cp sdd-skills/CLAUDE.md.template your-project/CLAUDE.md
```

Then replace the placeholders in `CLAUDE.md` with your project's own decisions.

I've used this in a new project, started from scratch, and it worked well for me there.

## How to use it

Open your project in Claude Code. Each step stops and waits for your review.

**Answer the open questions before you move on.** The spec and the plan each end up with a list of them. Anything left open there is something the next step may have to guess, and that's where drift starts.

1. **Spec it.** "Spec this out: users can apply a discount code at checkout."
   Read `spec.md`. If something's wrong, this is the cheapest place to fix it.
2. **Plan it.** "Plan spec 001."
   Look hardest at the Test/Eval Strategy section. It decides what "done" means.
3. **Break it down.** "sdd-tasks for spec 001."
   Skim the list and check that nothing is missing its verification.
4. **Build it.** "sdd-implement spec 001."
   The agent reports as it goes. At the end it hands you the manual checks, all at once.
   If a check still fails after 3 fix attempts, the agent is told to stop and ask you.

**Use one session per spec.** Start a new session for the next one. The spec files carry the context.

Typos, config tweaks and one-line fixes can skip the whole cycle. Ask Claude to fix them directly.

**Found a bug later?** Fix it in the same spec folder instead of starting a new one. If the spec itself was wrong, update it first.

## Three kinds of verification

Every requirement in the spec has to map to at least one of these:

- **Tests**, for anything with a defined correct output.
- **Evals**, for LLM output and judgment calls. Sample size and pass threshold are set in the plan, before there are any results to look at. Every run is logged, including the failed ones.
- **Manual checks**, for what can't be automated, like a clean install. You run these. The agent is told never to report one as passed on its own.

If the spec turns out to be wrong halfway through, the agent stops and proposes a change. Once you approve it, the change goes into the spec with a dated changelog line.

## Strict mode (default) and whole-flow mode

Whole-flow mode isn't vibe coding. It still writes the spec, the plan and the tasks, and only the review stops go away.

By default, the flow stops for review after every phase. For prototypes or time-boxed work, say "run the whole flow". That skips the review stops and keeps the verification rules, the manual checks and your approval of spec changes. The spec's changelog records that the mode was used. (This mode is defined in `CLAUDE.md.template`, so keep the workflow section.)

On the paper's spectrum from vibe coding to agentic engineering, strict mode sits at the agentic-engineering end; whole-flow mode drops the review stops but keeps the specs and the verification, which the paper calls the biggest difference between the two.

## Example

[`examples/001-classify-commit-type/`](examples/001-classify-commit-type/) is a real run of the skills on a toy feature: a small CLI that prints the conventional-commit type of a message. It has the spec, plan, tasks and eval results, done in whole-flow mode. The eval passed with 17/20 against a threshold of 16, and the misses are logged. It appears twice in the results: once during implementation, and once in the final run that closes the spec after the manual check. There's no `verification-changes.md` because no test or eval was changed. The code is left out, since the point is the process. To rerun it, or demo the skills, follow [`PROMPTS.md`](examples/001-classify-commit-type/PROMPTS.md): the inputs, in order.

## Known limitations (v0.1.0)

- **The rules are instructions, not enforcement.** No hooks or CI yet, so the agent can still break one. Read the diffs.
- **The agent checks its own work.** The same agent writes the code and the tests and runs both. Only the manual checks are independent.
- **It's not TDD.** Each test is its own task, right after the code it verifies, and the pair has to pass before either is checked off. But the test isn't written first.
- **No lighter version for mid-size changes.** Both modes write a spec, a plan and a task list. That's a lot for a change that's too big to be trivial and too small to need three documents.
- **One agent, one task at a time.** No parallel subagents.
- **Written for Claude Code.** I haven't tried it with other tools.

## Roadmap

Next up is moving the checks out of the agent's hands:

- a separate verifier agent that runs the tests and evals
- hooks that block a checkoff without a passing run
- test-first ordering
- a security review skill (I have an early version, but it needs rework before I share it)

Later: make the skills vendor-agnostic, so they work with other coding agents and models.

## Feedback

If you try it and something breaks or gets in your way, open an issue. That's the most useful thing you can give me. A star is nice too, and helps others find it.

## License

MIT. See [LICENSE](LICENSE).
