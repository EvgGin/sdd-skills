# Plan: Classify Commit Type

## Approach
One Python module holds a pure `classify(message)` function and a small
`main()` for the command line. `classify` takes the subject line, returns the
type of a supported prefix if there is one, and otherwise tries keyword rules
in a fixed priority order; the first type with a match wins, else `chore`.
Standard library only, no network or LLM calls.

## Files touched
- `commit_classifier.py` - new - `classify()`, the keyword rules and `main()`
- `pyproject.toml` - new - packaging, the `commit-type` command, pytest path
- `tests/test_classify.py` - new - tests for prefix and keyword behavior
- `tests/test_cli.py` - new - tests that run the CLI as a subprocess
- `evals/messages.json` - new - labelled eval messages
- `evals/run_eval.py` - new - scores the messages and applies the threshold

`setuptools` is used only to build the package at install time. The installed
tool has no dependencies.

## Data / interfaces
- `classify(message: str) -> str`: returns one of the six types; raises
  `ValueError` if the message is empty or whitespace.
- Command: `commit-type [MESSAGE]`; reads stdin when MESSAGE is absent. An
  empty argument is an empty message, not a request to read stdin.
- Exit codes: 0 on success; 2 on empty input or wrong usage, error on stderr.
- Eval entries: `{"message": ..., "expected": ..., "prefixed": true|false}`.

**Subject line:** the first line after stripping surrounding whitespace.

**Prefix:** a supported type at the start of the subject, then an optional
`(scope)`, an optional `!`, and a colon. Case-insensitive.

**Keyword rules:** case-insensitive, whole words, over the whole subject. An
unsupported prefix stays in the text, so `ci:` can match the `ci` keyword.
Priority order, highest first:

| # | Type | Keywords |
|---|---|---|
| 1 | docs | doc, docs, documentation, docstring(s), readme, changelog, typo(s) |
| 2 | test | test(s), testing, coverage, e2e |
| 3 | fix | fix(es/ed/ing), bug(s), bugfix, hotfix, crash(es), prevent(s), avoid(s), correct(s), resolve(s), broken |
| 4 | refactor | refactor(s/ed/ing), rename(s), restructure, reorganize, simplify, extract(s), move(s), cleanup, clean up, unused, deduplicate |
| 5 | chore | chore, bump(s), upgrade(s), dependency, dependencies, deps, release, gitignore, lint, ci, build |
| 6 | feat | feat, feature, add(s/ed), implement(s), introduce(s), support(s), allow(s), enable(s), create(s), new |
| - | chore | fallback when nothing matches |

`docs` and `test` come first because they say what was changed, while words
like "fix" and "add" are used for every kind of change. `feat` is last because
"add" is the least specific.

## Test/Eval Strategy
**Tests**
- FR1: run the CLI with a message argument; check the output.
- FR2: run the CLI with the message on stdin; same output as the argument.
- FR3: stdout is exactly the type and a newline, stderr is empty, exit code 0;
  also for stdin that isn't valid UTF-8.
- FR4: all six prefixes; scope, `!`, mixed case; the prefix beats conflicting
  keywords; `test the login flow` and `fix login` aren't treated as prefixes.
- FR5: each type is reached by a keyword; "Fix typo in README" gives `docs`;
  each adjacent pair in the priority order resolves to the higher one; only
  whole words match ("latest" isn't "test"); the body is ignored.
- FR6: `perf:` and `ci:` messages go through the keyword rules.
- FR7: "Misc updates" gives `chore` with empty stderr.
- FR8: empty and whitespace input, as argument and on stdin: empty stdout, an
  error on stderr, exit code 2.

**Evals**
- E1, classification quality (FR5, FR6, FR7): 24 messages, 20 without a prefix
  covering all six types and 4 with one, including a `ci:` message. Scoring is
  exact match against the label.
  - **Pass threshold: at least 16 of the 20 messages without a prefix (80%).**
  - The 4 prefixed messages are reported separately and must all match. They
    don't count toward the 16.
  - Labels describe what the change is, not what the keyword rules would say.
  - Messages, labels and keywords aren't changed to raise a passing score.

**Manual checks**
- M1, clean install (FR1, FR2): install into a new virtual environment, open a
  fresh shell and run the command. Exact steps are in tasks.md. Expected:
  `docs` for "Fix typo in README" as an argument, `fix` for
  "fix: handle empty input" on stdin.

## Sequencing notes
1. Prefix handling, then its tests.
2. Keyword rules, then their tests.
3. Eval messages and runner, then the eval run.
4. CLI and packaging, then the CLI tests. M1 comes last.

## Risks / open questions
- The same author writes the keywords and the eval messages, so the score is
  indicative, not an independent measurement.
- Keyword rules miss messages with no telltale word and can misread ones like
  "Add test mode to checkout". The spec accepts this trade-off.
