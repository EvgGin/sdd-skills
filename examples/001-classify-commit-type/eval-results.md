# Eval results: Classify Commit Type

| Date | Eval | Sample size | Threshold | Score | Result | Notes |
|---|---|---|---|---|---|---|
| 2026-12-22 | E1: classification quality | 20 without a prefix, 4 with | ≥16/20 (80%) without a prefix; 4/4 with | 16/20 (80%); 4/4 | pass | First run, exactly at the threshold. All 4 misses fell back to `chore` because no keyword matched: "Let users reset their password by email" (feat), "Show order total in the checkout sidebar" (feat), "Handle null user in session middleware" (fix), "Explain retry behaviour in the API guide" (docs). Nothing was tuned afterwards. |
| 2026-12-22 | M1 (manual): clean install and fresh shell | manual | `docs` for "Fix typo in README" as an argument; `fix` for "fix: handle empty input" on stdin | `docs`; `fix` | pass | Run by the user: installed into a new virtual environment, then run from the home folder in a new terminal. |
