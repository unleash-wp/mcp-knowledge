---
slug: wpcli-plugin-update-all-dry-run
title: "Updating all plugins at once on a live site"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/cli/commands/plugin/update/"
summary: "wp plugin update --all changes every plugin in one run, so preview it with --dry-run, export the database and restrict the kind of update."
fix: "Preview with --dry-run, take a backup, and use --minor, --patch or --exclude to limit the change."
aliases: ["plugin update --all", "update plugins", "mass update", "wp plugin update", "dry-run", "--minor", "--exclude", "update window"]
updated: 2026-12-20
---

## Why

One update run can change a dozen plugins, including major versions with new database tables or removed features. If the site breaks afterwards, it is unclear which update caused it. The update command can show what would change without changing anything, and it can limit the kind of update: `--minor` and `--patch` stay inside a release line, and `--exclude` leaves named plugins alone. Plugins under version control are skipped by default, which is right for checkouts that deploy through git.

Updating also runs plugin upgrade routines, so a database export before the run is the way back that a file copy cannot give.

## Right

```bash
wp plugin update --all --minor --exclude=woocommerce --dry-run
mkdir -p -m 700 ~/backups
wp db export ~/backups/before-plugin-update.sql
wp plugin update --all --minor --exclude=woocommerce
```

## Test

The preview must use exactly the flags of the real run. Read it and confirm the list matches what was planned. After the real run list the plugins again and open the key pages, the admin and a form submission. If something fails, deactivate the plugin updated last first, then restore from the export.

## Applies to

Staging and production sites managed with WP-CLI. Test updates on a copy before a maintenance window, and add `--include-vcs` (needs WP-CLI 3.0.0) only when a plugin under version control should really be updated in place. Write dumps outside the web root and delete them after the check.
