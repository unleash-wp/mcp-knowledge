---
slug: pattern-update-does-not-change-inserted-content
title: "Expecting a pattern update to change existing content"
type: guide
status: released
wordpress:
  min: "6.0"
source: "https://developer.wordpress.org/themes/patterns/introduction-to-patterns/"
summary: "Patterns registered by a theme are not synced: inserting one copies its blocks, so editing the pattern file later changes only new insertions."
fix: "Keep the slug stable, ship changes as new patterns when needed, and use a template part for shared parts."
aliases: ["Synced Pattern", "update pattern", "pattern change", "reusable block", "pattern copied", "not synced"]
updated: 2026-12-20
---

## Why

A pattern is a starting point. When someone inserts it, the editor copies the blocks into the post or template, and that copy has no link back to the file. Changes to the pattern in the theme do not reach pages that already used it. All patterns registered by a theme are of the type not synced. Only synced patterns created in the admin, formerly reusable blocks, update everywhere, and those cannot be shipped by a theme. If a part must stay the same across the whole site, such as a header or a footer, use a template part. Renaming a pattern slug does not touch old content either, but it removes the pattern from the inserter for new uses.

## Test

Insert a pattern into a post and save it. Edit the pattern file, for example change a heading, and reload the post: the saved heading must be unchanged. Insert the pattern again and confirm that the new copy has the new heading.

## Applies to

Theme and plugin patterns. Since WordPress 7.0 unsynced patterns and template parts open in content-only editing by default, so blocks nested in them need attributes with `"role": "content"` to stay editable. Plan upgrades with this in mind: changing block names or saved markup in a pattern file affects only newly inserted copies, and old copies keep the markup they were saved with.
