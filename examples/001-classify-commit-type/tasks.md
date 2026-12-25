# Tasks: Commit Type Classifier

- [x] T1: Write `evals/messages.json`: 20 unprefixed and 4 prefixed labelled
      messages. Freeze it before any classifier code exists.
      Verifies: success criterion "Eval" (used by T7)
- [x] T2: Implement `classify()` in `commit_type.py` per the plan's rules.
      Verifies: requirements 5-11
- [x] T3: Write and run the unit tests for `classify()`.
      Verifies: T2; requirements 5-8, 10, 11
- [x] T4: Implement `main()` in `commit_type.py`.
      Verifies: requirements 1-4, 9
- [x] T5: Write and run the command-line tests.
      Verifies: T4; requirements 1-4, 8, 9
- [x] T6: Write `evals/run_eval.py`, with the 16/20 threshold.
      Verifies: success criterion "Eval"
- [x] T7: Run eval E1 and record it in `eval-results.md`. Pass: at least 16/20.
      Verifies: T1, T2, T6; requirements 7, 11
- [x] T8: Write `pyproject.toml` with the `commit-type` command.
      Verifies: requirements 1, 2 (checked by M1)

## Manual checks (run by me after all tasks above are done)
- [x] M1: Install and run from a fresh shell.
      1. From the project folder:
         `python3 -m venv ~/.local/share/commit-type`
         `~/.local/share/commit-type/bin/pip install .`
         `ln -s ~/.local/share/commit-type/bin/commit-type ~/.local/bin/commit-type`
      2. Open a new terminal, in any other folder.
      3. `commit-type "Fix typo in README"` prints `docs`.
      4. `echo "Add dark mode" | commit-type` prints `feat`.
      Verifies: T8; requirements 1, 2
