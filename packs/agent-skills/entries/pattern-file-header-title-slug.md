---
slug: pattern-file-header-title-slug
title: "Theme pattern file with an incomplete header"
type: guide
status: released
wordpress:
  min: "6.0"
source: "https://developer.wordpress.org/themes/patterns/registering-patterns/"
summary: "A pattern file in the theme's patterns folder is registered only if its header has a Title and a namespaced Slug; add Categories so people can find it."
fix: "Start the file with a docblock that has Title, Slug in the form theme-slug/name, and Categories."
aliases: ["Pattern Header", "patterns folder", "pattern missing in inserter", "pattern slug", "Title Slug Categories", "pattern not registered", "block patterns", "add patterns", "pattern files"]
updated: 2026-12-20
---

## Why

WordPress scans the `patterns` folder of the active theme and registers each PHP file from the docblock at its top. When the Title or the Slug is missing it skips the file and logs a notice, so the pattern never shows up. The slug has to be unique and namespaced as `theme-slug/pattern-name`. A pattern that reuses another slug is ignored because a pattern with that slug is already registered, and a child theme can use this on purpose to replace a parent pattern. The `Categories` field is not required for registration, but a pattern without a category is hard to find in the inserter. The file name has no effect on registration.

## Wrong

```php
<?php
/**
 * Title: Hero with call to action
 * Categories: banner
 */
?>
<!-- wp:group -->
<div class="wp-block-group"></div>
<!-- /wp:group -->
```

## Right

```php
<?php
/**
 * Title: Hero with call to action
 * Slug: acme-theme/hero-cta
 * Categories: banner
 */
?>
<!-- wp:group -->
<div class="wp-block-group"></div>
<!-- /wp:group -->
```

## Test

Turn on `WP_DEBUG` and load any admin page: the log must hold no message about a pattern file that could not be registered. Open the inserter and search for the title.

## Applies to

Block themes and classic themes with a `patterns` folder, WordPress 6.0 and later. Plugins register patterns with `register_block_pattern()` instead.
