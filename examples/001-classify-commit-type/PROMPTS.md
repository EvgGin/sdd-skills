# Prompts used for this example

These are the inputs that produced the files in this folder, in order. Use them to rerun the example or to demo the skills.

**Your run won't match exactly.** The model may ask different questions, pick different keywords or write a different eval set, so the score can differ too. That's expected. What should stay the same is the process: questions before the spec, the threshold set in the plan before any code, every eval run logged, the manual check left to you, and one full run of all tests and evals before the spec is called complete.

## 1. Setup

Follow the Setup steps in the main README, in a new empty project. Then fill in two sections of `CLAUDE.md`:

- **Locked decisions:** Python 3, standard library only, pytest for tests.
- **Architecture boundaries:** a single module plus a CLI entry point. No network calls, no LLM calls.

## 2. Spec

```
/sdd-specify A command-line tool that reads a commit message (as an argument or from stdin) and prints its conventional-commit type: feat, fix, docs, test, refactor or chore. It uses simple keyword rules, no LLM. If the message already starts with a type prefix (e.g. "fix: ..."), use that. Since picking the type is a judgment call, it needs an eval: a labelled set of about 20 realistic commit messages, with the pass threshold decided before the first run. Also one manual check: install it and run it from a fresh shell.
```

It asked two questions before writing the spec. The answers given:

- No prefix and no keyword match (e.g. "Misc updates") → print `chore`, no warning.
- A prefix outside the six types (e.g. `perf:`, `ci:`) → ignore it and use the keyword rules.

If your run asks different questions, answer them in the same spirit: keep it simple, and keep the output to the six types.

## 3. Approve the spec and run the rest (with "Run the whole flow" mode)

```
Spec approved. Run the whole flow. Answers to the spec's open questions:
- Threshold: 16/20 (80%) on the messages without a prefix, or the whole set if it stays small.
- Prefixed messages: at most 3-4, including one perf: or ci: to test the unknown-prefix rule.
- Tie-break: a fixed priority order, written in the plan. "Fix typo in README" should come out as docs.
- Multi-line: subject line only.
```

The agent then writes the plan and tasks, implements them, runs the tests and the eval, and hands you the manual check (M1 in `tasks.md`).

## 4. Report the manual check

Run the M1 steps from `tasks.md` yourself, both the argument and the piped one, then tell the agent the result, for example:

```
M1 passed: `docs` and `feat`, as expected.
```

The agent ticks the last task and M1 only after this message.

## 5. The final run

You don't type anything here. After your M1 message, the agent should run all the tests and the eval again, log the eval as a new row, and go through the spec's requirements and success criteria, naming the check that covers each one. Only then should it call the spec complete.
