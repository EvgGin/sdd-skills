# Spec: Classify Commit Type

## Overview
A command-line tool that takes a commit message and prints its
conventional-commit type: `feat`, `fix`, `docs`, `test`, `refactor` or
`chore`.

## User Stories
- As a developer, I want to pass a commit message to a command and get its
  type, so that I don't have to decide the type by hand.
- As a developer, I want to pipe a commit message into the command, so that I
  can use it with other command-line tools and scripts.
- As a developer who already writes type prefixes, I want the tool to respect
  my prefix, so that it never overrides a choice I made.

## Functional Requirements
1. The user can provide the commit message as a command-line argument.
2. The user can provide the commit message on stdin when no argument is given.
3. For any non-empty message, the tool prints exactly one of `feat`, `fix`,
   `docs`, `test`, `refactor` or `chore` to standard output, with nothing else
   on standard output, and signals success.
4. If the message starts with one of the six types as a conventional-commit
   prefix, the tool prints that type, whatever the rest of the message says.
   - Optional scope and breaking-change markers are recognized, e.g.
     `feat(api): ...`, `fix!: ...`.
   - Letter case is ignored, e.g. `Fix: ...` gives `fix`.
   - A type word without the prefix form does not count as a prefix, e.g.
     `test the login flow` or `fix login`.
5. If the message has no supported prefix, the tool chooses the type using
   simple, fixed keyword rules. The same message always gives the same type.
6. If the message starts with a prefix outside the six types (e.g. `perf: ...`,
   `ci: ...`), that prefix is not printed as the type. The message is
   classified by the keyword rules instead.
7. If no keyword rule matches, the tool prints `chore`, with no warning.
8. If the message is empty or only whitespace, the tool prints no type, shows
   an error message separately from standard output, and signals failure.

## Out of Scope
- Using an LLM or any network service to classify messages.
- Types beyond the six listed.
- Looking at the changed files or the diff.
- Reading commits from a repository's history, or classifying several messages
  in one run.
- Rewriting commit messages or adding prefixes to them.
- Validating messages against the conventional-commit format.
- User-configurable keyword rules.
- Confidence scores or explanations of the chosen type.

## Success Criteria
- Messages with a supported prefix always give that prefix's type.
- The same message gives the same result as an argument and on stdin.
- **Eval:** classification quality is measured on a labelled set of about 20
  realistic commit messages covering all six types. The pass threshold is
  decided before the first run, and the tool meets it.
- **Manual check:** after installing the tool, the user can run it from a fresh
  shell and get a correct result.

## Open Questions
None open. Answered by the user on 2026-12-22:
- **Pass threshold:** 16/20 (80%) on the messages without a prefix.
- **Prefixed messages in the eval:** at most 3-4, including one `perf:` or
  `ci:` message to exercise requirement 6.
- **Several types match:** a fixed priority order, written in the plan.
  "Fix typo in README" gives `docs`.
- **Multi-line messages:** only the subject line is used.

## Changelog
- 2026-12-22: spec created.
- 2026-12-22: spec approved; open questions answered (see above).
- 2026-12-22: whole flow run (review stops skipped: plan, tasks, implement).
