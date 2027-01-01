---
title: planning_insert_list_item drops a placeholder's continuation lines only when they are indented
tier: fact
domains:
  - troubleshooting
status: active
last_updated: 2027-01-01
id: list-placeholder-continuation-must-be-indented
confidence: high
last_verified: 2027-01-01
verify_command: |
  #!/usr/bin/env bash
  set -euo pipefail
  d=$(mktemp -d); mkdir -p "$d/.planning/.meta"; cd "$d"
  echo '{"mode":"lg"}' > .planning/.meta/workspace.json
  S="${PP_REPO:-$PWD}/scripts"
  CLAUDE_PROJECT_DIR="$d" bash "$S/init-phase.sh" P >/dev/null 2>&1
  ! grep -rn 'for complex ones)_' .planning && echo "no leftover placeholder line"
  cd /; rm -rf "${d:?}"
provenance:
  - .planning/fix-issue-31-plugin-command-paths-closer-notes-and-gitignore/
sources:
  - scripts/lib/planning.sh
  - templates/lg/task.md
tags:
  - gotcha
  - templates
invalidated_by:
  - planning_insert_list_item removes a placeholder up to its closing `)_` instead of by indentation
---

# planning_insert_list_item drops a placeholder's continuation lines only when they are indented

## Claim

`planning_insert_list_item` (in `scripts/lib/planning.sh`) removes a list's
`_(no … yet …)_` placeholder when it adds the first item. It removes the placeholder line
plus the **indented** lines straight after it. A continuation line that starts at column 0
is kept.

`templates/lg/task.md`'s `(no atoms yet` placeholder spans two lines, and the second was not
indented. Every closing task, and every task after its first atom, kept a stray
`or run /start-atom … for complex ones)_` line. Found while fixing #31.

## How to verify

Run `verify_command` with `PP_REPO` set to this repo. A new phase's closer `task.md` files
must not contain the fragment.

## Instead

Keep a template placeholder on one line, or indent every continuation line. `tests/run.sh`
(section "issue #31") fails if any placeholder text survives the first insert.

## Consequences

Any new multi-line placeholder in `templates/lg/` needs the same indentation, or it leaves
junk in every plan.
