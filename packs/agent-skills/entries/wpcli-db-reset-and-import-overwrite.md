---
slug: wpcli-db-reset-and-import-overwrite
title: "Resetting or importing a database on the wrong site"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/cli/commands/db/reset/"
summary: "wp db reset drops and recreates the database from wp-config.php credentials, so confirm the target and take an export before any reset or import."
fix: "Check which site the command targets, export the database, and avoid --yes until the target is certain."
aliases: ["wp db reset", "wp db import", "delete database", "overwrite database", "db export", "--yes", "wrong site", "backup before import"]
updated: 2026-12-20
---

## Why

The reset command runs `DROP DATABASE` and `CREATE DATABASE` with the credentials in the `wp-config.php` it finds, and the `--yes` flag skips the confirmation. Run from the wrong folder, in the wrong container or over SSH to the wrong host, it empties a database that nobody meant to touch. The import command runs whatever SQL the file holds. A dump that contains `DROP TABLE` statements replaces the current tables, and the command does not create the database itself.

Neither command has a dry run. The protection is the order of steps: identify the site, save a copy, then act.

## Wrong

```bash
wp db reset --yes
```

## Right

```bash
wp config path
wp config get DB_NAME
wp option get siteurl
mkdir -p -m 700 ~/backups
wp db export ~/backups/backup-before-import.sql
wp db import new-content.sql
```

## Test

Compare the printed config path, `DB_NAME` and `siteurl` with the site you meant to change before running a write. After an import, check the site and keep the backup file until the result has been confirmed. Restore it with the import command if the check fails.

## Applies to

All WP-CLI versions. Containers, SSH aliases and the `--path` and `--url` options decide which database is hit. Production databases are changed only with a tested backup and an agreed window. Write dumps outside the web root and delete them after the check.
