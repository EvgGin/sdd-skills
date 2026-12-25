# Spec: Commit Type Classifier

## Overview
A command-line tool that reads a commit message and prints its
conventional-commit type, so the developer doesn't have to pick one by hand.

## User Stories
- As a developer, I want to pass a commit message to a command and get its
  type back, so that I can label commits consistently without deliberating.
- As a developer, I want to pipe a message in, so that I can use the tool in
  scripts.
- As a developer, I want a type I already wrote to be kept, so that the tool
  never overrides my own choice.

## Functional Requirements
1. The tool accepts a commit message as a command-line argument.
2. When no argument is given, the tool reads the message from stdin.
3. When an argument is given, it is used and stdin is ignored.
4. For any non-empty message, the tool prints exactly one of `feat`, `fix`,
   `docs`, `test`, `refactor` or `chore` on a single line of standard output,
   with nothing else, and exits successfully.
5. If the message starts with one of the six types as a prefix (e.g.
   `fix: ...`), the tool prints that type, whatever the rest of the message
   says. Letter case is ignored, and an optional scope and breaking-change
   marker are accepted (e.g. `Fix: ...`, `feat(api): ...`, `feat(api)!: ...`).
6. If the message starts with any other prefix (e.g. `perf: ...`,
   `ci: ...`), the prefix is ignored and the rest of the message is classified
   by the keyword rules.
7. Messages without a recognized prefix are classified by simple, fixed
   keyword rules. The same message always gives the same type.
8. If no keyword rule matches, the tool prints `chore`, with no indication
   that it was a fallback.
9. If the message is empty or only whitespace, the tool prints no type, writes
   a short error to standard error and exits with a failure status.
10. If the message has several lines, only the subject line (the first
    non-blank line) is considered.
11. If a message matches keywords for more than one type, a fixed priority
    order decides. "Fix typo in README" gives `docs`.

## Out of Scope
- Types other than the six listed, including mapping other prefixes to them.
- Rewriting the message or adding a prefix to it.
- Reading from git history or running as a git hook.
- Classifying several messages in one run.
- User-configurable rules, confidence scores or explanations of the choice.
- Any use of a language model or the network.

## Success Criteria
- Every functional requirement can be demonstrated from the command line.
- **Eval:** on 20 labelled, realistic commit messages without a prefix,
  covering all six types, at least 16 (80%) are classified correctly. The
  threshold and the labels are fixed before the first run, and neither is
  changed to turn a fail into a pass. The set also holds at most 3-4 prefixed
  messages, including one with an unknown prefix (`perf:` or `ci:`). They are
  reported separately, since they involve no judgment.
- **Manual check:** the developer installs the tool, opens a fresh shell, and
  gets the right type for a message given as an argument and one piped in.

## Open Questions
None.

## Changelog
- 2026-12-25: spec created.
- 2026-12-25: open questions answered by the developer: eval threshold set to
  16/20 on unprefixed messages; up to 4 prefixed messages allowed in the eval
  set; requirement 10 added (subject line only); requirement 11 added
  (priority order for ties).
- 2026-12-25: whole flow run (review stops skipped: plan, tasks, implement).
