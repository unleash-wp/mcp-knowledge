---
slug: wpcli-scripts-fail-fast
title: "Operations script that keeps going after a failed command"
type: guide
status: released
wordpress: {}
source: "https://make.wordpress.org/cli/handbook/references/config/"
summary: "A shell script around WP-CLI continues after an error by default, so stop on failure, log each command, and keep writes behind an explicit flag."
aliases: ["set -euo pipefail", "wp-cli.yml", "script error", "CI WP-CLI", "maintenance script", "apply Flag", "wp-cli automation"]
updated: 2026-12-20
---

## Why

Shell runs the next line after a failed command unless told otherwise. A script that exports the database and then runs a replace carries on with the replace when the export failed, and the backup it relied on does not exist. Pipes hide failures in the left part, and unset variables expand to nothing, which can turn a path into the root of a folder.

WP-CLI exits with a non zero code on errors, so `set -euo pipefail` is enough to stop on them. Put the stable target in a `wp-cli.yml` so that each call is short, and keep destructive steps behind an explicit option. Default runs in CI should only read, such as `core version`, `plugin list` and `theme list`.

## Right

```bash
#!/usr/bin/env bash
set -euo pipefail

APPLY="${1:-}"
run() { echo "[$(date -u +%FT%TZ)] wp $*"; wp "$@"; }

BACKUPS="$HOME/backups"
mkdir -p -m 700 "$BACKUPS"

run core version
run option get siteurl
run plugin list --status=active
if [ "$APPLY" = "--apply" ]; then
  run db export "$BACKUPS/backup-$(date +%F).sql"
  run search-replace 'http://old.example' 'https://new.example' --skip-columns=guid --dry-run
  run search-replace 'http://old.example' 'https://new.example' --skip-columns=guid
fi
```

## Test

Start the script without the flag and confirm that it only reads. Make the export fail on purpose, for example with an unwritable folder, and confirm that the script stops before the replace. Check the log for every command and its exit code.

## Applies to

Maintenance, deployment and CI scripts that call WP-CLI. Dry runs belong in the default path, and writes in the branch that needs the flag. Write dumps outside the web root and delete them after the check.
