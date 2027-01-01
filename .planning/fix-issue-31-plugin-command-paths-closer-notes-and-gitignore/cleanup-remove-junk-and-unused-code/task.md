---
title: Cleanup — remove junk and unused code
tier: plan
domains:
  - planning
status: active
last_updated: "2027-01-01"
plan_kind: task
parent: fix-issue-31-plugin-command-paths-closer-notes-and-gitignore
depends_on: []
parallelizable: false
mandatory: true
---

# Task: Cleanup — remove junk and unused code

**Phase**: `fix-issue-31-plugin-command-paths-closer-notes-and-gitignore`

## Goal
[One sentence describing the deliverable end-state for this task.]

## Atoms
[Atomic checkbox items that will be picked up by subagents. Each atom should be
something a single subagent can complete in one focused pass.

For complex atoms that need explicit subagent context, spawn a standalone atom file
via `/start-atom "Atom name" --parent cleanup-remove-junk-and-unused-code` — these become files
under `atoms/` that subagents read via the planning MCP.

Inline checkbox vs. standalone atom file — see anti-pattern doc:
.documentation/standards/atom-granularity.md.]

- [ ] Scope it: diff against where this phase started — only what this phase created or changed is in scope
- [ ] Remove scratch/test scripts, debug files, temp output and backups this phase created
- [ ] Remove probe logging, one-off test functions and commented-out code
- [ ] Remove code, helpers, imports and dependencies left unused by abandoned approaches
- [ ] Remove this plan's own closer notes.md files (scaffolded by the pre-fix script; placeholder-only)
- [ ] Delete the probe plugin and throwaway repos under the session scratchpad
- [ ] Remove the now-unused lg `.gitignore` call path if nothing else uses it (archive-plan still does, so the helper stays)
- [ ] Never refactor code this phase did not touch; when unsure, record it in notes.md instead of deleting

## Decisions Made
[Task-level decisions. Format: `**Decision**: rationale`.]

## Status
**Currently active** — gates on the three work tasks.

Status enum: `draft | active | paused | done | archived`

## Dependencies
This task does not currently depend on other tasks. Edit `depends_on:` in frontmatter
to declare dependencies on other tasks within the same phase. Tasks with no
inter-dependencies should set `parallelizable: true`.

---

## Layer reference
- **Phase** (`../phase.md`): the strategic grouping this task belongs to
- **This task**: the bounded deliverable
- **Atoms** (`atoms/<atom-slug>.md`): subagent hand-off units (sequential within this task)
- **Notes** (`notes.md`): cross-cutting references for this task's implementation
