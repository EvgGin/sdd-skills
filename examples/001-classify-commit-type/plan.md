# Plan: Commit Type Classifier

## Approach
One standard-library Python module holds a pure `classify(message)` function
and a thin command-line `main()`. The function takes the subject line, returns
a known type prefix if there is one, strips any other prefix, then tries the
keyword rules in priority order. A `pyproject.toml` declares a `commit-type`
command so the tool can be installed.

## Files touched
- `commit_type.py` — new — `classify()`, keyword rules, `main()`
- `pyproject.toml` — new — package metadata and the `commit-type` command
- `tests/test_commit_type.py` — new — unit and command-line tests
- `evals/messages.json` — new — the labelled eval set
- `evals/run_eval.py` — new — scores the set, exits non-zero below threshold

## Data / interfaces
- `classify(message: str) -> str`; raises `ValueError` on a blank message.
- Command: `commit-type [MESSAGE]`; reads stdin when `MESSAGE` is absent.
  Exit 0 with the type on stdout; exit 1 with an error on stderr if blank.
  An empty-string argument counts as given, so it is an error.
- Prefix: a single word, optional `(scope)`, optional `!`, then `:`.
- Eval item: `{"message": str, "label": str, "prefixed": bool}`.

**Keyword rules.** Whole words, case ignored. The first type that matches, in
this priority order, wins:

1. `docs`: readme, doc, docs, documentation, document, documented, docstring,
   docstrings, typo, typos, changelog
2. `test`: test, tests, testing, pytest, coverage
3. `fix`: fix, fixes, fixed, bug, bugs, bugfix, hotfix, crash, crashes, broken,
   regression, prevent, handle, correct, incorrect, wrong, resolve, leak
4. `refactor`: refactor, refactored, refactoring, rename, extract, simplify,
   cleanup, clean up, reorganize, restructure, move, split, deduplicate
5. `chore`: bump, upgrade, dependency, dependencies, deps, release, gitignore,
   ci, lint, build
6. `feat`: add, adds, added, support, allow, let, implement, introduce, create,
   enable, show, new
7. Nothing matched: `chore`

Subject-matter words (docs, test) come before action words, so "Fix typo in
README" is `docs` and "Fix flaky checkout test" is `test`. `feat` comes last
because "add" appears in every kind of commit.

## Test/Eval Strategy
**Tests** (pytest)
- R1, R2, R3: run the command with an argument, with stdin, and with both.
- R4: stdout is exactly the type plus a newline, stderr is empty, exit 0.
- R5: all six prefixes, plus `Fix:`, `feat(api):`, `feat(api)!:`; the prefix
  wins over keywords in the rest (`feat: fix the README`).
- R6: `perf: simplify the query` gives `refactor`; `ci: add workflow` gives
  `feat`, so the prefix itself is not used.
- R7: one example per type; keywords match whole words only ("Address" does
  not match "add").
- R8: "wip" gives `chore`, with empty stderr.
- R9: empty and whitespace-only input, by argument and by stdin: empty stdout,
  non-empty stderr, exit 1.
- R10: a keyword in the body has no effect; leading blank lines are skipped.
- R11: "Fix typo in README" gives `docs`, plus one case per adjacent pair in
  the priority order.

**Evals**
- E1, type accuracy (R7, R11): N=20 unprefixed messages. Scoring: exact match
  with the label. **Pass: at least 16/20 (80%).** A further 4 prefixed
  messages, one of them `perf:`, are reported separately and don't count
  towards the score. The set is written before the classifier.

**Manual checks**
- M1, fresh-shell install (R1, R2): install, open a new shell, run once with an
  argument and once with piped input. Exact steps are in tasks.md.

## Sequencing notes
Eval set first, then classifier, tests, command line, tests, eval, packaging.

## Risks / open questions
- The same author wrote the rules and the eval messages, so E1 is likely
  optimistic compared with real commit history.
- If E1 fails and the keywords are adjusted, the set has been tuned against and
  a later pass is weaker evidence. Any such run is noted in eval-results.md.
- A one-word subject label such as `README: mention Docker` counts as an
  unknown prefix (R6), so "README" is ignored.
- Installing fetches setuptools to build the package. The tool itself has no
  dependencies and makes no network calls.
