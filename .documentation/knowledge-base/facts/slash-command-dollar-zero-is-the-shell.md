---
title: $0 inside a slash command's bash is the shell, not the command file
tier: fact
domains:
  - troubleshooting
status: active
last_updated: 2027-01-01
id: slash-command-dollar-zero-is-the-shell
confidence: high
last_verified: 2027-01-01
verify_command: |
  #!/usr/bin/env bash
  # Costs one small Haiku call. Prints ROOT=[<plugin dir>] when Claude Code substitutes the placeholder.
  set -euo pipefail
  d=$(mktemp -d); mkdir -p "$d/.claude-plugin" "$d/commands"
  echo '{"name":"probe","version":"0.0.1"}' > "$d/.claude-plugin/plugin.json"
  printf -- '---\ndescription: probe\n---\nReply with exactly this text and nothing else: ROOT=[${CLAUDE_PLUGIN_ROOT}]\n' > "$d/commands/where.md"
  (cd "$d" && claude -p --model haiku --plugin-dir "$d" "/probe:where" | grep -F "ROOT=[$d]")
  rm -rf "${d:?}"
provenance:
  - .planning/fix-issue-31-plugin-command-paths-closer-notes-and-gitignore/
sources:
  - commands/plan-status.md
  - https://github.com/the-glitch-kingdom/persistent-planning/issues/31
tags:
  - gotcha
  - claude-code
  - plugins
invalidated_by:
  - Claude Code runs command bash as a script file with the command path as $0
  - Claude Code stops substituting ${CLAUDE_PLUGIN_ROOT} in command text
---

# $0 inside a slash command's bash is the shell, not the command file

## Claim

A slash command's markdown is a prompt. Claude runs its bash blocks through the Bash tool
in its own shell, so `$0` is the shell (`/bin/bash`), never the command file.
`"$(dirname "$(readlink -f "$0")")/../scripts"` resolves to `/usr/bin/../scripts`.

`${CLAUDE_PLUGIN_ROOT}` **is** reliable: Claude Code substitutes it as text in a plugin's
command files when it loads them, so Claude sees the plugin's absolute path. Verified on
Claude Code 2.1.358 with `--plugin-dir`; the official codex plugin's commands rely on the
same substitution.

Found in #31: every persistent-planning command used the `$0` path and only worked through
a hand-made link at `~/.claude/skills/persistent-planning/scripts`.

## How to verify

Run `verify_command`. It loads a throwaway plugin whose command echoes the placeholder, and
checks that Claude replies with the plugin's real path.

## Instead

In a plugin command, locate bundled files with `${CLAUDE_PLUGIN_ROOT}`. Check that the
expected file exists before using the path, so an unsubstituted placeholder (the command
text copied outside a plugin, where the shell expands it to an empty string) falls through
to another location instead of failing. See the resolution block in `commands/plan-status.md`.

## Consequences

Any path a command computes from `$0`, `BASH_SOURCE` or the current folder is wrong in a
plugin install. Tests that run a command's bash from the plugin's own checkout won't notice,
because the fallbacks happen to work there.
