# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Claude Code **plugin** (not an app): markdown skills, slash commands, bash init scripts, and a thin CLI. There is no build step and no bundler. "Running" it means invoking the shell scripts or the CLI directly.

```bash
npm test                                       # tests/run.sh — bash smoke tests over the init scripts

# Exercise the init scripts (they write into $CLAUDE_PROJECT_DIR or $PWD)
bash scripts/detect-mode.sh --explain          # prints sm|lg + why
bash scripts/init-planning.sh "Some task"      # sm mode
bash scripts/init-phase.sh "Some phase"        # lg mode (refuses in sm)
bash scripts/init-task.sh  "Some task" --parent <phase-slug>
bash scripts/init-atom.sh  "Some atom" --parent <task-slug>
bash scripts/plan-status.sh                    # completion table (--complete / --nudge for machines)
bash scripts/archive-plan.sh <slug>            # retire a completed plan (--all-complete, --force, --dry-run)
PLANNING_FORCE=1 bash scripts/init-task.sh ... # overwrite existing artifacts

# CLI (update/policy/status/relink; most logic lives in claude-plugin-runtime)
node bin/persistent-planning.js status
node scripts/link-skills.js                    # postinstall: symlink skills into .claude/skills/
```

`tests/run.sh` is plain bash asserts (no framework) running the real scripts against `mktemp -d` workspaces — see `.documentation/testing/test-suite.md`. Ad-hoc: `CLAUDE_PROJECT_DIR=/tmp/pp-test bash scripts/init-phase.sh "X"`. The scripts are idempotent — they skip existing files and warn rather than overwrite.

## Architecture

**Two distribution paths, one tree.** The same directory ships as a Claude Code marketplace plugin (`.claude-plugin/plugin.json` + `marketplace.json`, loaded via `${CLAUDE_PLUGIN_ROOT}`) *and* as an npm package (`postinstall` → `scripts/link-skills.js` symlinks `skills/` into the consuming project's `.claude/skills/` and registers the SessionStart hook). Anything a user needs at runtime must exist in **both** paths.

**Runtime is delegated.** `bin/persistent-planning.js`, `hooks/session-start.js`, and `scripts/link-skills.js` are ~20-line shims over `@theglitchking/claude-plugin-runtime` (update policy, postinstall linking, hook registration). Don't reimplement update/policy/link logic here — it belongs upstream.

**Behavior lives in markdown, not code.** `skills/persistent-planning/SKILL.md` is the pattern (filesystem-as-working-memory, Manus-style). `commands/*.md` are prompt files that tell Claude which bash script to shell out to. Each resolves `SCRIPT_DIR` from `${CLAUDE_PLUGIN_ROOT}/scripts` (Claude Code substitutes it as text in plugin command files), then `node_modules/@theglitchking/persistent-planning/scripts`, then this checkout's `scripts/`, keyed on `lib/planning.sh`. Never `$0`: a command's bash runs in Claude's shell, so `$0` is the shell (#31). Editing behavior usually means editing markdown.

### sm vs lg mode

`scripts/detect-mode.sh` resolves mode: `.planning/.meta/workspace.json` `"mode"` wins (sticky override), else ≥2 distinct git authors in 90 days → `lg`, else `sm`. Git failure or non-repo → `sm`.

- **sm** (`init-planning.sh`): `.planning/<slug>/{task_plan.md, notes.md}`. Self-contained — heredoc templates inline, its own slugify copy, no `lib/planning.sh`. **This is v2 behavior preserved bit-for-bit; do not refactor it into the shared lib.**
- **lg** (`init-phase.sh` / `init-task.sh` / `init-atom.sh`): four layers — phase → task → atom, plus notes as cross-cutting (not hierarchical) context at phase or task scope. All three source `scripts/lib/planning.sh` and render `templates/lg/*.md` via `planning_render_and_log`. All three hard-refuse when mode ≠ lg.

**Creating a child writes it into its parent's list.** `init-task.sh` inserts the new task into `phase.md`, `init-atom.sh` inserts the new atom into `task.md`, both via `planning_insert_list_item` in `scripts/lib/planning.sh` — above the first `MANDATORY` entry, so the three closers stay last by construction. `init-phase.sh` scaffolds all three closers as real task dirs with `mandatory: true` (`task.md` and `atoms/`, no `notes.md`: a closer's notes go in the phase `notes.md`, #31), and `plan-status.sh` refuses COMPLETE while one of those is not `status: done`. The gate is additive; plans without `mandatory:` behave as before. See `.documentation/architecture/lg-plan-artifact-lifecycle.md`.

Layer vocabulary is canonical (**phase / task / atom / notes**) and appears in templates, docs, and command descriptions — keep it consistent. Scheduling default is dependencies-first (`depends_on:`) then parallelism (`parallelizable: true` only when no inter-deps). Atoms are sequential within a task; `init-atom.sh` auto-assigns `sequence:` as max+1 by grepping sibling atom files, and resolves the parent phase by walking `.planning/*/<task-slug>/task.md`.

**Frontmatter contract.** Every `templates/lg/*.md` artifact carries HEWTD 2.2.0+ frontmatter with `tier: plan` and `plan_kind: phase|task|atom`; `version` is deliberately omitted (optional for plan tier). Status enums differ by layer: phase/task use `draft|active|paused|done|archived`, atoms use `ready|in_progress|done|blocked` (+ reopen with `reopened_at:`). This frontmatter is what makes plans readable by semantic-memory's MCP for subagent hand-off — changing it breaks that integration.

**Template rendering** is sed placeholder substitution (`FOO_PLACEHOLDER=value` args). Template dir is resolved as `$CLAUDE_PROJECT_DIR/templates/lg` first, then `$SCRIPT_DIR/../templates/lg` — the second is the real path for installed users; keep both fallbacks when touching path logic.

**Every plan ends with three mandatory phases** — cleanup of junk/unused code, then validate via testing, then a documentation pass — seeded into `scripts/init-planning.sh` (sm, phases 5-7) and `templates/lg/phase.md` (lg, closing tasks). They must stay last; `tests/run.sh` asserts the ordering. In a project that uses hit-em-with-the-docs (`planning_uses_hewtd`: a `.documentation/` tree or `.claude/hit-em-with-the-docs.json`, never a machine-wide install; sm has its own copy), the docs step is worded as a full hewtd pass: sm via `DOCS_PHASE_PLACEHOLDER`, lg via `DOCS_CLOSER_PLACEHOLDER` plus a hewtd atom list in `init-phase.sh`. The slug is the same in both. Rationale in `.documentation/standards/mandatory-closing-phases.md`.

**Completion is derived, never declared.** `scripts/plan-status.sh` is the single implementation of "is this plan done?" — every checkbox checked, or `status: done` in the top-level artifact's frontmatter. `hooks/session-start.js`, the `/plan-status` command, and `archive-plan.sh`'s pre-flight check all shell out to it; don't add a second copy of the rule. `archive-plan.sh` moves completed plans into the gitignored `.planning/.archive/` and stamps them — it never deletes. A tracked plan is also untracked (`git rm --cached`, files kept), since an ignore rule never applies to tracked files (#26); a plan with staged changes stays tracked with a warning. **Only `.archive/` is ignored; active plans are tracked**, because they are what teammates and subagents read. Only `archive-plan.sh` writes that entry (`planning_ensure_archive_gitignored`, creating `.gitignore` if needed); creating a plan never edits `.gitignore` (#31). A pre-existing blanket `.planning/` line from v1 is warned about by the init scripts and archive (`planning_warn_planning_ignored`; sm keeps a self-contained copy), never rewritten. Protocol in `.documentation/procedures/plan-completion-and-archive.md`.

**Rules are seeded once, by the init scripts.** Every `templates/rules/*.md` is copied into the project's `.claude/rules/` by all four init scripts when that file is absent — never overwritten, not even under `PLANNING_FORCE`, because once written the rule is the repo's. Adding a rule means dropping a file in `templates/rules/`. The one exception is `templates/git-workflow-section.md` (the plan's git requirements: sync main, branch, commit per phase, one PR): it is *appended* to whatever git workflow rule the repo already has (filename matching `git.?(work)?flow`, e.g. babel-fish's `git-workflow.md`), or creates `git-workflow.md` — once, keyed on the marker comment in its first line. lg uses `planning_seed_rules` in `scripts/lib/planning.sh`; `init-planning.sh` keeps its own copy of the loop. Only the plugin's own `templates/rules/` is read, never the project's.

The hook merges its nudge into the runtime's single `SessionStart` JSON response by intercepting the one stdout write — the runtime exposes no append hook, and a second response line would be invalid. It fails open.

**Skill dirs are symlinks, and a real directory is drift.** `scripts/lib/skill-link.js` reclaims one — renaming it to `<name>.bak-<ISO8601>` before the runtime's linker runs — because the runtime skips a non-symlink destination permanently, which let v1's copied skill dirs execute frozen code for months (issue #10). The hook detects the same drift every session and, under `updatePolicy: auto`, repairs it once per plugin version. Nothing is ever deleted. Details in `.documentation/architecture/skill-linking-and-reclaim.md`.

**Docs are hewtd-managed.** They live in `.documentation/<domain>/`, not `docs/`. Create with `npx hewtd integrate <file> -a`, retire with `npx hewtd archive <file>`, regenerate indexes with `npx hewtd maintain --quick`. `INDEX.md`/`REGISTRY.md` are generated — editing them by hand is denied by a guard and overwritten anyway. A custom `reference` domain is registered in `.claude/hit-em-with-the-docs.json`.

## Release checklist

Version appears in **three** places and they must match: `package.json`, `.claude-plugin/plugin.json`, and `.claude-plugin/marketplace.json` (both the `metadata.version` and the plugin entry).

If a change depends on a new `@theglitchking/claude-plugin-runtime`, the dependency range in `package.json` is a **fourth** coupled site, and shipping it means a runtime publish plus a coordinated rollout — marketplace consumers resolve the runtime from the shared `~/.claude/plugins/npm-cache/`, not a vendored copy. Prefer a change that leaves the runtime alone. Anything that must *repair* an existing install cannot go through `postinstall` at all: a marketplace install never runs it. See `.documentation/procedures/plugin-update-delivery.md`.

The `files` array in `package.json` gates what npm consumers actually get. v3.0.0 shipped broken because `scripts/` and `templates/` were missing from it — new runtime directories must be added there, and the published tarball verified (`npm pack` + inspect) before release.

Every release gets a `CHANGELOG.md` entry.
