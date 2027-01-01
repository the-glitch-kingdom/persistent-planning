---
title: Closing tasks get no notes file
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

# Task: Closing tasks get no notes file

**Phase**: `fix-issue-31-plugin-command-paths-closer-notes-and-gitignore`

## Goal
`init-phase.sh` scaffolds the three mandatory closers without a `notes.md`, and no task.md keeps a stray placeholder line once atoms are added.

## Atoms
[Atomic checkbox items that will be picked up by subagents. Each atom should be
something a single subagent can complete in one focused pass.

For complex atoms that need explicit subagent context, spawn a standalone atom file
via `/start-atom "Atom name" --parent closing-tasks-get-no-notes-file` — these become files
under `atoms/` that subagents read via the planning MCP.

Inline checkbox vs. standalone atom file — see anti-pattern doc:
.documentation/standards/atom-granularity.md.]

- [ ] Remove the closer `notes.md` render from `scaffold_closer` in `scripts/init-phase.sh` (phase notes.md and `init-task.sh` notes.md stay)
- [ ] Reword the cleanup closer atom "record it in notes.md" to point at the phase notes (`../notes.md`)
- [ ] Fix the leftover `or run /start-atom … for complex ones)_` line: the "(no atoms yet" placeholder in `templates/lg/task.md` spans two lines and the continuation is not indented, so `planning_insert_list_item` drops only the first. Make the placeholder removable whole (indent the continuation, or one line)
- [ ] Check `planning_insert_list_item`'s other placeholder (`templates/lg/phase.md` "no tasks yet") for the same bug
- [ ] Update the script header comment and `init-phase.sh` output listing if they mention closer notes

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
