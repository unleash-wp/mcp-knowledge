---
slug: pattern-php-no-page-context
title: "Pattern file that uses page or post functions"
type: guide
status: released
wordpress:
  min: "6.0"
source: "https://developer.wordpress.org/themes/patterns/using-php-in-patterns/"
summary: "PHP in a pattern file runs when the pattern content is built, not while a page renders, so functions that need the current query or post do not work."
fix: "Use blocks that read the context at render time, such as Post Title or Query Loop, or the Block Bindings API."
aliases: ["Pattern PHP", "the_title Pattern", "is_page Pattern", "get_posts Pattern", "pattern dynamic content", "Block Bindings"]
updated: 2026-12-20
---

## Why

A pattern's block markup is produced from the PHP file once and is plain HTML when it is used in the editor or on the front end. At that point the global query and post are not set up, so `is_page()`, `is_single()`, `get_post()` and `the_title()` give nothing useful. Authors who know classic template parts expect them to work. What they get is empty or wrong output that was frozen into the markup. For data that depends on the page, use blocks that fetch it at render time, such as Post Title, Query Loop or Search, or bind values with Block Bindings.

## Wrong

```php
<?php
/**
 * Title: Page heading
 * Slug: acme-theme/page-heading
 */
?>
<!-- wp:paragraph -->
<p><?php the_title(); ?></p>
<!-- /wp:paragraph -->
```

## Right

```php
<?php
/**
 * Title: Page heading
 * Slug: acme-theme/page-heading
 */
?>
<!-- wp:post-title {"level":2} /-->
```

## Test

Insert the pattern into two pages with different titles and open both: each must show its own title. Check the saved markup for text that came from a PHP function.

## Applies to

Pattern files in the `patterns` folder. Functions that do not depend on the request, such as translation and `get_theme_file_uri()`, are fine.
