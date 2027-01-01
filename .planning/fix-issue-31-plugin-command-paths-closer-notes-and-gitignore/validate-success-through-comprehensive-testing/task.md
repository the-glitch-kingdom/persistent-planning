---
title: Validate success through comprehensive testing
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

# Task: Validate success through comprehensive testing

**Phase**: `fix-issue-31-plugin-command-paths-closer-notes-and-gitignore`

## Goal
[One sentence describing the deliverable end-state for this task.]

## Atoms
[Atomic checkbox items that will be picked up by subagents. Each atom should be
something a single subagent can complete in one focused pass.

For complex atoms that need explicit subagent context, spawn a standalone atom file
via `/start-atom "Atom name" --parent validate-success-through-comprehensive-testing` — these become files
under `atoms/` that subagents read via the planning MCP.

Inline checkbox vs. standalone atom file — see anti-pattern doc:
.documentation/standards/atom-granularity.md.]

- [ ] We need to validate success thoroughly through comprehensive testing of our changes: as this phase's tasks are written, add an atom here for each check they need
- [ ] Cover every kind that applies: unit tests for new and changed logic, integration and end-to-end runs through the real entry points, edge cases and failure paths
- [ ] Prove every claim this phase makes with a test that fails if it breaks
- [ ] Test the invariant after mutation, not the shape of a freshly rendered template
- [ ] Cover the failure mode that prompted the work, not just the happy path
- [ ] Unit (tests/run.sh): no `commands/*.md` contains `readlink -f "$0"` or `~/.claude/skills/persistent-planning/scripts`; every script-running command names `${CLAUDE_PLUGIN_ROOT}/scripts` before any other path
- [ ] Unit: run each command's resolution block in bash with CLAUDE_PLUGIN_ROOT set to the repo, unset, and left as the literal placeholder, from a cwd holding a decoy `scripts/` without our scripts; it must pick the plugin dir, then fall through to node_modules, never the decoy
- [ ] Regression #31 (notes): new lg phase writes exactly phase.md + notes.md + three closer task.md and no closer notes.md; count placeholder-only files = 1 (phase notes); `init-task.sh` still writes task notes.md
- [ ] Regression (placeholder fragment): after the first `init-atom.sh` into a fresh task and in every scaffolded closer, no line matches `for complex ones)_` and no `(no atoms yet` text remains; same for phase.md after the first task
- [ ] Regression #31 (.gitignore): with a committed `.gitignore`, sm init and lg init leave it unmodified (`git status --short .gitignore` empty); replace the issue-#15 asserts that expected init to append
- [ ] Archive still writes the rule: archive-plan on a repo without the entry adds `.planning/.archive/` once and the archived plan is ignored and untracked (re-run the #26 block)
- [ ] Edge: blanket `.planning/` in `.gitignore` still warns at sm and lg init and is never rewritten
- [ ] Update `tests/run.sh:59` and `:102` expectations only where they assert closer notes; phase/task notes asserts stay
- [ ] Mutation check: revert each fix in turn against the new tests and confirm they fail
- [ ] End-to-end, plugin install: `claude -p --plugin-dir <repo>` run `/persistent-planning:plan-status` and `/persistent-planning:start-planning` in a throwaway repo that has its own `scripts/` dir and no `~/.claude/skills/persistent-planning`; confirm our scripts ran (Haiku, small budget)
- [ ] End-to-end, npm tarball: `npm pack`, install into a throwaway project, run the npm fallback path to `plan-status.sh` and `init-phase.sh`
- [ ] Run the full suite green before closing this task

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
