---
slug: wpcli-bulk-delete-list-first
title: "Deleting content in bulk without looking at the list first"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/cli/commands/post/delete/"
summary: "wp post delete has no dry run and --force skips the trash, so list the same selection first and count it before deleting."
fix: "Run the list command with the same filters, check the count and a sample, then pass the IDs to the delete command."
aliases: ["wp post delete", "--force", "mass deletion", "bulk delete", "post list ids", "skip trash", "wp user delete", "wp post list"]
updated: 2026-12-20
---

## Why

The delete command takes IDs and acts on them at once. Without `--force` posts go to the trash, so the step can be undone. With `--force` they are removed for good. A filter written from memory, such as a post type or a status, often matches more than expected, and a command substitution hides the list that was actually passed. User deletion and reassignment have the same shape.

The command has no preview option, so the preview is a list command with identical filters. Printing the count and a few titles shows whether the selection is what was meant. A database export before a large delete gives a way back that the trash does not.

## Right

```bash
mkdir -p -m 700 ~/backups
wp db export ~/backups/before-delete.sql
wp post list --post_type=page --post_status=draft --format=count
wp post list --post_type=page --post_status=draft --fields=ID,post_title --format=table
wp post delete $(wp post list --post_type=page --post_status=draft --format=ids)
```

## Test

Compare the counted number with the expected one, scan the printed titles, and run the delete without `--force` first so the items land in the trash. Verify the remaining content, empty the trash only afterwards, and keep the export until then.

## Applies to

Bulk deletes of posts, users, comments and terms with WP-CLI on any site, and most of all on production. The shell has limits on argument length, so very large selections need to be processed in batches. Write dumps outside the web root and delete them after the check.
