# Eval results: Commit Type Classifier

| Date | Eval | Sample size | Threshold | Score | Result | Notes |
|---|---|---|---|---|---|---|
| 2026-12-25 | E1: type accuracy | 20 | ≥16/20 (80%) | 17/20 (85%) | pass | First run, no tuning. Three misses, all falling back to `chore`: "Login button does nothing on Safari" (fix), "Explain how to run the app locally" (docs), "Cover edge cases in the URL validator" (test). Prefixed, not scored: 4/4. |
| 2026-12-25 | M1 (manual): fresh-shell install | manual | argument prints `docs`, piped input prints `feat` | Developer reported a pass; the pasted output shows `commit-type "Fix typo in README"` printing `docs` | pass | Pasted output covers the argument case only, run from the project folder. |
| 2026-12-25 | E1: type accuracy | 20 | ≥16/20 (80%) | 17/20 (85%) | pass | Final verification run on the final code. Same three misses. Test suite also passed (36). |
