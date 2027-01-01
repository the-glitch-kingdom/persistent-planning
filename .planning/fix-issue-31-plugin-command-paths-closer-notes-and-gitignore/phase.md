---
title: Fix issue 31 plugin command paths closer notes and gitignore
tier: plan
domains:
  - planning
status: active
last_updated: "2027-01-01"
plan_kind: phase
parent: null
---

# Phase: Fix issue 31 plugin command paths closer notes and gitignore

## Goal
Resolve issue #31: every slash command finds its scripts in a plugin install, a new lg phase writes no placeholder-only notes files for its closing tasks, and creating a plan never touches `.gitignore` (the rule is added when the first plan is archived).

## Tasks
[Tasks created with `/start-task --parent fix-issue-31-plugin-command-paths-closer-notes-and-gitignore` will be tracked here.
Each task is a bounded deliverable. Tasks default to dependencies-first scheduling.
Tasks with no inter-dependencies can be marked `parallelizable: true` in their frontmatter
so subagent teams can pick them up concurrently.]

- [ ] **Command script paths resolve in plugin installs** (`command-script-paths-resolve-in-plugin-installs`)
- [ ] **Closing tasks get no notes file** (`closing-tasks-get-no-notes-file`)
- [ ] **Gitignore rule added at archive time only** (`gitignore-rule-added-at-archive-time-only`)
- [ ] **Cleanup — remove junk and unused code** (`cleanup-remove-junk-and-unused-code`) (MANDATORY — third-to-last)
- [ ] **Validate success through comprehensive testing** (`validate-success-through-comprehensive-testing`) (MANDATORY — second-to-last)
- [ ] **Documentation pass — a full hit-em-with-the-docs pass to create/update/deprecate as many docs as needed to capture all our changes: new procedures, tools, troubleshooting steps, gotchas, KB articles, etc. Never include secrets or passwords** (`documentation-pass-create-update-deprecate-docs`) (MANDATORY — last)

> The three mandatory closing tasks above MUST remain the last three tasks of this phase.
> Add new tasks above them; never after. A phase cannot be marked `done` until all three
> are `done`, and none may be `parallelizable` — they gate on everything before them.
>
> - **Cleanup**: remove what this phase left behind — scratch and test scripts, temp
>   output, debug logging, one-off test functions, commented-out code, and code, imports
>   or dependencies left unused by abandoned approaches. Only what this phase changed;
>   never refactor code it did not touch. It runs before validation so the tests prove
>   every deletion safe.
> - **Validate success**: we need to validate success thoroughly through comprehensive
>   testing of our changes. Write the tests into this phase as you write its tasks --
>   don't wait to be asked. Add each check as an atom of the validation task, every kind
>   that applies: unit tests for new and changed logic, integration and end-to-end runs
>   through the real entry points, a regression test for the problem that prompted the
>   work, edge cases and failure paths, and the full existing suite. Each must fail if
>   the change breaks.
> - **Documentation pass**: create/update/deprecate every doc this phase touches —
>   what it is, where it lives, how to fix it, how to operate it, why it matters.
>   Capture new procedures, tools, troubleshooting steps, gotchas and KB articles too.
>   Never include secrets or passwords. Write the docs work into this phase as you write
>   its tasks -- don't wait to be asked. Add an atom to the documentation task for each
>   doc they create, change or make stale, naming the file.
>   If hit-em-with-the-docs is installed, you MUST use it for this pass --
>   `npx hewtd integrate <file> -a` to create, `npx hewtd archive <file>` to retire,
>   `npx hewtd maintain --quick` to regenerate indexes. Never hand-edit INDEX.md or
>   REGISTRY.md; they are generated.

## Decisions Made
**Keep notes.md for phases and tasks**: the template gives Claude a fixed structure to record findings, decisions and errors (user, 2027-01-01). Only the three closers lose theirs: their task.md already lists every step, and a closer's notes belong in the phase notes.md.
**No lg short form** and **no keep-finished-plans-in-git setting**: declined (user, 2027-01-01). Archiving stays the model; #26's untracking stands.
**Rules seeding stays at plan creation**: `.claude/rules/persistent-planning.md` and the git-workflow section are the accepted exception to "creating a plan changes nothing outside .planning/" (user, 2027-01-01). Explain it in the PR and on the issue.
**sm changes are limited to removing the .gitignore append**: sm stays otherwise bit-for-bit; its notes.md is kept.
**Out of scope, noticed**: `durably-fix-stale-skill-dir-drift-issue-10` shows as `blocked` in `/plan-status`; not touched here.

## Status
**Currently active** — three work tasks (independent, parallelizable) then the three mandatory closers.

Status enum: `draft | active | paused | done | archived`

When all tasks are `done`, mark this phase `done`. Checking every box in this phase
IS the completion signal — `/plan-status` reads it straight off the artifacts.

When complete, retire it with `/archive-plan fix-issue-31-plugin-command-paths-closer-notes-and-gitignore`: the whole
directory (tasks and atoms with it) moves to the gitignored
`.planning/.archive/fix-issue-31-plugin-command-paths-closer-notes-and-gitignore/` and the frontmatter above is stamped
`status: archived` + `archived_on`. Nothing is destroyed.

---

## Layer reference (lg mode)
- **Phase** (this file): strategic grouping of related tasks
- **Task** (`.planning/fix-issue-31-plugin-command-paths-closer-notes-and-gitignore/<task-slug>/task.md`): bounded deliverable
- **Atom** (`.planning/fix-issue-31-plugin-command-paths-closer-notes-and-gitignore/<task-slug>/atoms/<atom-slug>.md`): subagent hand-off unit
- **Notes** (`.planning/fix-issue-31-plugin-command-paths-closer-notes-and-gitignore/notes.md` or per-task `notes.md`): cross-cutting references
