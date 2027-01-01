---
title: Gitignore rule added at archive time only
tier: plan
domains:
  - planning
status: active
last_updated: "2027-01-01"
plan_kind: task
parent: fix-issue-31-plugin-command-paths-closer-notes-and-gitignore
depends_on: []
parallelizable: true
mandatory: false
---

# Task: Gitignore rule added at archive time only

**Phase**: `fix-issue-31-plugin-command-paths-closer-notes-and-gitignore`

## Goal
Creating a plan (sm or lg) never modifies `.gitignore`; `archive-plan.sh` remains the only writer of `.planning/.archive/`, as it already is with create-if-missing.

## Atoms
[Atomic checkbox items that will be picked up by subagents. Each atom should be
something a single subagent can complete in one focused pass.

For complex atoms that need explicit subagent context, spawn a standalone atom file
via `/start-atom "Atom name" --parent gitignore-rule-added-at-archive-time-only` — these become files
under `atoms/` that subagents read via the planning MCP.

Inline checkbox vs. standalone atom file — see anti-pattern doc:
.documentation/standards/atom-granularity.md.]

- [ ] Remove the `planning_ensure_archive_gitignored "${ROOT}"` call from `scripts/init-phase.sh`
- [ ] Remove the append from `scripts/init-planning.sh` step 5 (sm self-contained copy); keep the warning when `.gitignore` ignores all of `.planning/`, since that is about sharing active plans and changes no file
- [ ] Keep the same warning in lg init (call a warn-only path, not the appending helper)
- [ ] Fix the now-wrong header comment in `init-planning.sh` ("Adds .planning/ to .gitignore (optional)")
- [ ] Confirm `archive-plan.sh` still adds the rule on first archive (`planning_ensure_archive_gitignored "${ROOT}" 1`) before the move, so the archived plan is never left unignored

## Decisions Made
[Task-level decisions. Format: `**Decision**: rationale`.]

## Status
**Currently active** — atoms defined; work through them in order.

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
