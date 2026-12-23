---
slug: the-content-filter-without-loop-guard
title: "the_content filter that changes content everywhere"
type: guide
status: released
wordpress:
  min: "3.3"
source: "https://developer.wordpress.org/reference/hooks/the_content/"
summary: "A the_content callback that adds output must first check where it runs, or the output also lands in feeds, excerpts, REST answers and other loops."
fix: "Return $content unchanged unless is_singular(), in_the_loop() and is_main_query() are all true."
aliases: ["the_content Filter", "append to content", "in_the_loop", "is_main_query", "Feed"]
signals:
  - match: 'add_filter\s*\(\s*[''"]the_content[''"]'
    class: context
    language: php
    condition: "Does the callback add or change output without checking where it runs?"
    unless: '\b(?:in_the_loop|is_main_query)\s*\('
    unlessIn: file
updated: 2026-12-20
---

## Why

`the_content` runs wherever post content is rendered: the main page, other loops and widgets, feeds, REST `content.rendered` and generated excerpts. A callback that always appends a call to action puts it into all of them. `is_main_query()` is true for the global query, and `in_the_loop()` reads the loop flag of that same global query. Together they limit the callback to the main loop. A secondary `WP_Query` loop that runs inside the main loop still passes, so add `is_singular()` or a post type check for the pages you mean.

## Wrong

```php
<?php
add_filter( 'the_content', function ( $content ) {
	return $content . '<p class="acme-cta">Subscribe</p>';
} );
```

## Right

```php
<?php
add_filter( 'the_content', function ( $content ) {
	if ( ! is_singular( 'post' ) || ! in_the_loop() || ! is_main_query() ) {
		return $content;
	}
	return $content . '<p class="acme-cta">Subscribe</p>';
} );
```

## Test

Open the feed, the blog index and a single post. The extra markup must appear only on the single post. Request the post through the REST API and check that `content.rendered` does not contain it.

## Applies to

All `the_content` callbacks that add or wrap output. Callbacks that only fix existing markup, such as replacing a shortcode, may run everywhere on purpose.
