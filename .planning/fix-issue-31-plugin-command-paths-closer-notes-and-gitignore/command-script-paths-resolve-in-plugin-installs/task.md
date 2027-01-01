---
title: Command script paths resolve in plugin installs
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

# Task: Command script paths resolve in plugin installs

**Phase**: `fix-issue-31-plugin-command-paths-closer-notes-and-gitignore`

## Goal
All five script-running commands (`archive-plan`, `plan-status`, `start-atom`, `start-planning`, `start-task`) resolve their scripts from `${CLAUDE_PLUGIN_ROOT}/scripts` first, with working fallbacks, and none reads `$0`.

## Atoms
[Atomic checkbox items that will be picked up by subagents. Each atom should be
something a single subagent can complete in one focused pass.

For complex atoms that need explicit subagent context, spawn a standalone atom file
via `/start-atom "Atom name" --parent command-script-paths-resolve-in-plugin-installs` — these become files
under `atoms/` that subagents read via the planning MCP.

Inline checkbox vs. standalone atom file — see anti-pattern doc:
.documentation/standards/atom-granularity.md.]

- [ ] Replace the `SCRIPT_DIR="$(dirname "$(readlink -f "$0")")/../scripts"` line in all five `commands/*.md` with one resolution block: `${CLAUDE_PLUGIN_ROOT}/scripts` (plugin install; Claude Code substitutes it as text in command files, verified with a `--plugin-dir` probe), then `node_modules/@theglitchking/persistent-planning/scripts` (npm), then `scripts/` only when it holds `init-phase.sh` (developing this plugin)
- [ ] Guard the unsubstituted case: if the value still reads as the literal placeholder or the dir lacks the script, fall through instead of failing
- [ ] Drop the dead `~/.claude/skills/persistent-planning/scripts` fallback from every command (the skill dir ships only SKILL.md; that path exists in no install)
- [ ] Keep each command's prose ("If the script isn't found…") consistent with the new order
- [ ] Check `.documentation/troubleshooting/stale-skill-dir-drift.md` and any other doc that tells users to run scripts from `~/.claude/skills/persistent-planning/scripts`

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
