---
slug: wpcli-search-replace-backup-and-dry-run
title: "Running search-replace on a live database without a backup or dry run"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/cli/commands/search-replace/"
summary: "wp search-replace rewrites rows in place, so export the database first, run it with --dry-run, and skip the guid column."
fix: "Export the database, run the same command with --dry-run, read the report, then run it without the flag."
aliases: ["search-replace", "change domain", "URL migration", "http to https", "replace in database", "dry-run", "guid", "site move"]
updated: 2026-12-20
---

## Why

A wrong search string or a wrong target site changes thousands of rows and cannot be undone without a backup. The command handles serialized data and JSON-escaped slashes, but it is still a write to every matching column. By default it works on the tables registered with `$wpdb`, which on multisite means the tables of the current site unless `--network` is given. Tables without a primary key are skipped. Post GUIDs are meant to stay unchanged, so the documented examples skip that column.

## Wrong

```bash
wp search-replace 'http://old.example' 'https://new.example'
```

## Right

```bash
wp option get siteurl
mkdir -p -m 700 ~/backups
wp db export ~/backups/before-replace.sql
wp search-replace 'http://old.example' 'https://new.example' --skip-columns=guid --dry-run
wp search-replace 'http://old.example' 'https://new.example' --skip-columns=guid
wp cache flush
wp rewrite flush
```

## Test

Compare the dry-run report with the expected number of changed tables and rows. After the real run, repeat the dry run: it must report zero replacements. Open a few pages, an image and a serialized setting such as a widget to confirm that nothing broke, and keep the export until the site has been checked.

## Applies to

Domain, protocol and path changes with WP-CLI on any WordPress version. Add `--all-tables-with-prefix` to include unregistered tables with the site prefix, `--precise` for hard serialized data, and `--export` to write the changed SQL to a file instead of the database. Write dumps outside the web root and delete them after the check.
