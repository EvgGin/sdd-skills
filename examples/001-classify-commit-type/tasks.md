# Tasks: Classify Commit Type

- [x] T1: Create `commit_classifier.py` with `classify()`: subject line, prefix
      detection, `ValueError` on empty input, `chore` fallback. Create
      `pyproject.toml` with the pytest path.
      Verifies: FR4, FR7, FR8
- [x] T2: Write and run prefix, fallback and empty-input tests in
      `tests/test_classify.py`.
      Verifies: T1 (FR4, FR7, FR8)
- [x] T3: Add the keyword rules and priority order from plan.md to `classify()`.
      Verifies: FR5, FR6
- [x] T4: Add and run tests for keywords, priority order, whole-word matching,
      subject line only and unsupported prefixes.
      Verifies: T3 (FR5, FR6)
- [x] T5: Write the 24 labelled messages in `evals/messages.json` and the
      runner `evals/run_eval.py`, with the threshold from plan.md.
      Verifies: FR5, FR6, FR7
- [x] T6: Run eval E1 and record it in `eval-results.md`. Pass: at least 16/20
      without a prefix, and 4/4 with one.
      Verifies: T3, T5 (FR5, FR6, FR7)
- [x] T7: Add `main()` to `commit_classifier.py`: argument or stdin, output,
      errors, exit codes.
      Verifies: FR1, FR2, FR3, FR7, FR8
- [x] T8: Write and run `tests/test_cli.py`, running the CLI as a subprocess.
      Verifies: T7 (FR1, FR2, FR3, FR7, FR8)
- [x] T9: Add package metadata and the `commit-type` command to
      `pyproject.toml`.
      Verifies: FR1, FR2 (through M1 only)

## Manual checks (run by me after all tasks above are done)
- [x] M1: Clean install and run from a fresh shell.
      1. `python3 -m venv ~/commit-type-check`
      2. `~/commit-type-check/bin/pip install /tmp/sdd-dryrun/commit-classifier`
      3. Open a new terminal, in any folder outside the project.
      4. `source ~/commit-type-check/bin/activate`
      5. `commit-type "Fix typo in README"` prints `docs`
      6. `echo "fix: handle empty input" | commit-type` prints `fix`
      Verifies: T9 (FR1, FR2)
