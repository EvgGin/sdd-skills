---
name: sdd-specify
description: Use when starting a new feature or capability and no spec exists yet for it. Turns a feature description into a spec.md capturing what the feature does and why, without implementation detail. Trigger phrases include "spec this out", "let's spec", "new feature:", "write a spec for".
---

# SDD: Specify

Turn a feature description into `specs/<NNN-slug>/spec.md`. This phase captures
**what** and **why** — never **how**. No frameworks, databases, APIs, file
names, or any other implementation detail belong here; that's the `sdd-plan`
phase's job.

## Steps

1. **Determine the spec number and slug.**
   - List existing directories under `specs/`.
   - Next number = highest existing `NNN` + 1, zero-padded to 3 digits
     (start at `001` if `specs/` doesn't exist yet).
   - Slug = short kebab-case name derived from the feature description.

2. **Check for ambiguity before writing anything.**
   If the feature description leaves genuine open questions that would change
   what gets built (not how it gets built), ask them now, one at a time,
   before drafting the spec. Do not guess and silently encode an assumption
   into the spec. Do not ask about implementation choices — those are locked
   in CLAUDE.md or belong to the plan phase.

3. **Write `specs/<NNN-slug>/spec.md`** using this template:

```markdown
# Spec: <Feature Name>

## Overview
1-2 sentences: what this feature lets the user do.

## User Stories
- As a [user], I want [capability], so that [benefit].

## Functional Requirements
Numbered, testable statements. Each one should be verifiable as done/not done.
1. ...
2. ...

## Out of Scope
Explicitly excluded from this spec.

## Success Criteria
How we'll know this feature works — observable behavior, not implementation.

## Open Questions
Anything left unresolved that the plan phase needs to address.

## Changelog
- YYYY-MM-DD: spec created.
```

4. **Stop.** Tell me the file path, summarize the spec in 2-3 sentences, and
   wait for my review. Do not proceed to `sdd-plan` automatically.

## Notes
- Use one session per spec. If this session already worked on a different
  spec, tell me and suggest a new session before continuing. The spec files
  carry the context.
- Keep requirements testable and implementation-agnostic.
- If CLAUDE.md or a roadmap doc already lists this feature as a milestone,
  it's fine to reference that for scope, but still write the spec in this
  feature's own words.
- Later phases may amend this spec (see their spec amendment rule). Every
  amendment gets a dated line under `## Changelog`.
