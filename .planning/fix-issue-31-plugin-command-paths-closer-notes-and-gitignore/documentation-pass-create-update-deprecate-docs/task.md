---
title: Documentation pass — full hit-em-with-the-docs pass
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

# Task: Documentation pass — full hit-em-with-the-docs pass

**Phase**: `fix-issue-31-plugin-command-paths-closer-notes-and-gitignore`

## Goal
[One sentence describing the deliverable end-state for this task.]

## Atoms
[Atomic checkbox items that will be picked up by subagents. Each atom should be
something a single subagent can complete in one focused pass.

For complex atoms that need explicit subagent context, spawn a standalone atom file
via `/start-atom "Atom name" --parent documentation-pass-create-update-deprecate-docs` — these become files
under `atoms/` that subagents read via the planning MCP.

Inline checkbox vs. standalone atom file — see anti-pattern doc:
.documentation/standards/atom-granularity.md.]

- [ ] As this phase's tasks are written, add an atom here for each doc they create, change or make stale, naming the file — check the existing docs for ones this work makes wrong
- [ ] `CLAUDE.md`: command script resolution order; closers have no notes.md; init scripts no longer touch .gitignore (archive-plan alone shares `planning_ensure_archive_gitignored`)
- [ ] `.documentation/procedures/plan-completion-and-archive.md`: .gitignore entry is written on first archive, not at plan creation
- [ ] `.documentation/architecture/lg-plan-artifact-lifecycle.md` and `.documentation/architecture/lg-mode.md`: file list of a new phase
- [ ] `.documentation/standards/mandatory-closing-phases.md`: closers carry task.md only; notes go in the phase notes.md
- [ ] `.documentation/troubleshooting/stale-skill-dir-drift.md`: drop the `~/.claude/skills/persistent-planning/scripts` path
- [ ] `.documentation/testing/test-suite.md`, `.documentation/quickstart/examples.md`, `.documentation/reference/workspace-json.md`: check for closer notes / gitignore claims
- [ ] New troubleshooting entry: "/plan-status (or any command) says script not found in a plugin install" — cause (`$0` is the shell) and fix (upgrade; `${CLAUDE_PLUGIN_ROOT}`)
- [ ] KB fact (gotcha): `$0` inside a slash command's bash is the shell, not the command file; use `${CLAUDE_PLUGIN_ROOT}`, which Claude Code substitutes as text in plugin command files — with the probe as verify_command
- [ ] KB fact (gotcha): `planning_insert_list_item` drops only indented continuation lines of a placeholder
- [ ] `CHANGELOG.md`: Unreleased entry for #31 (what changed, what was declined and why)
- [ ] Full hit-em-with-the-docs pass: create/update/deprecate as many docs as needed to capture all our changes
- [ ] Create docs with `npx hewtd integrate <file> -a`; retire superseded ones with `npx hewtd archive <file>` — never by deleting
- [ ] Capture every new procedure and tool: what it is, where it lives, how to run it
- [ ] Add a troubleshooting entry for the symptom someone will actually search for
- [ ] Record each gotcha (a non-obvious failure with an observed fix) as a knowledge-base fact tagged `gotcha`, with an `## Instead` section
- [ ] Write KB articles for anything operational under `.documentation/knowledge-base/`
- [ ] Update every existing doc this phase made wrong — a stale doc is worse than a missing one
- [ ] Never include secrets, passwords, tokens or keys in any doc
- [ ] Run `npx hewtd maintain --quick` and `npx hewtd audit`; resolve every error
- [ ] Never hand-edit INDEX.md or REGISTRY.md — they are generated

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
