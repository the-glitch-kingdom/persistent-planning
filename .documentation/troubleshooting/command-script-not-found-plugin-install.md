---
title: A slash command can't find its script in a plugin install
tier: guide
domains:
  - troubleshooting
audience:
  - developers
tags: []
status: active
last_updated: '2027-01-01'
version: 1.0.0
purpose: Why a persistent-planning command fails to find its script in a plugin install (issue #31), and how to fix it.
estimated_read_time: 2 minutes
word_count: 243
last_validated: '2027-01-01'
backlinks: []
---

# A slash command can't find its script in a plugin install

## Symptom

persistent-planning is installed as a Claude Code plugin (marketplace). `/plan-status`,
`/start-planning`, `/start-task`, `/start-atom` or `/archive-plan` fails with
`bash: /usr/bin/../scripts/plan-status.sh: No such file or directory` (or similar). Or
it runs a script from the repo's **own** `scripts/` folder instead of the plugin's. The
common workaround was a link at `~/.claude/skills/persistent-planning/scripts`.

## Cause

Versions up to 3.6.2 set the path in each command file like this:

```bash
SCRIPT_DIR="$(dirname "$(readlink -f "$0")")/../scripts"
```

Claude runs a command's bash in its own shell, so `$0` is the shell (`/bin/bash`), not
the command file. The path came out as `/usr/bin/../scripts`. Both fallbacks were dead
in a plugin install: `scripts/` is the user's own repo, and
`~/.claude/skills/persistent-planning/scripts` exists in no current install (the skill
folder ships only `SKILL.md`). Reported as
[#31](https://github.com/the-glitch-kingdom/persistent-planning/issues/31).

## Fix

Update the plugin (`/plugin`, or `/persistent-planning:update` for npm installs). Each
command now resolves `SCRIPT_DIR` in this order and takes the first that holds
`lib/planning.sh`:

1. `${CLAUDE_PLUGIN_ROOT}/scripts`. Claude Code substitutes this as text in plugin
   command files.
2. `node_modules/@theglitchking/persistent-planning/scripts` (npm install).
3. `scripts` (only when developing this plugin in its own checkout).

Keying on `lib/planning.sh` means a repo's own `scripts/` folder never matches. If none
matches, the command tells you the scripts aren't installed instead of guessing.

After updating, the `~/.claude/skills/persistent-planning` link is no longer needed.

## Check

```bash
grep -n 'readlink -f "$0"' ~/.claude/plugins/cache/*/persistent-planning/*/commands/*.md
```

No output for the version you run means it has the fix.

## Related

- KB fact: [`$0` in a slash command is the shell](../knowledge-base/facts/slash-command-dollar-zero-is-the-shell.md)
- [Stale skill dir drift](stale-skill-dir-drift.md), the other way an old copy could run
