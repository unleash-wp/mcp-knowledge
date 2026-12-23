---
slug: classic-theme-secondary-query-reset-postdata
title: "Secondary WP_Query in a template without wp_reset_postdata()"
type: ai-mistake
status: released
wordpress:
  min: "3.0"
source: "https://developer.wordpress.org/themes/classic-themes/basics/the-loop/"
summary: "After a loop over your own WP_Query, the global $post still holds the last post of that query, so the rest of the template, the sidebar and the footer show wrong data until wp_reset_postdata() is called."
fix: "Loop with the object you made, call wp_reset_postdata() after the loop, and keep the main query for the page content."
aliases: ["wp_reset_postdata", "wp_reset_query", "new WP_Query in template", "the_post global post", "second loop", "related posts loop", "setup_postdata", "wrong post after loop", "have_posts"]
updated: 2026-12-20
---

## Why

`the_post()` on a query object sets the global `$post` and the template tags such as `the_title()` read from it. A second `WP_Query` changes that global, and it does not change back when the loop ends. Code after the loop, for example `the_permalink()` in the footer or a comment form, then works on the last post of the secondary query. `wp_reset_postdata()` restores `$post` from the main query; it is the right call after a `WP_Query` loop, while `wp_reset_query()` belongs after `query_posts()`, which is not advised.

Call the methods on your own object: `$related->have_posts()` and `$related->the_post()`. The global `have_posts()` and `the_post()` belong to the main query. Keep the call to `wp_reset_postdata()` even when the loop has no results, which is also the reason to put it after the closing brace of the `if`. Use `'no_found_rows' => true` for a list without pagination to skip the count query.

## Wrong

```php
<?php
$related = new WP_Query( array( 'posts_per_page' => 3, 'category__in' => wp_get_post_categories( get_the_ID() ) ) );
while ( $related->have_posts() ) {
	$related->the_post();
	the_title( '<h3>', '</h3>' );
}
// The next template tag still uses the last related post.
the_permalink();
```

## Right

```php
<?php
$related = new WP_Query(
	array(
		'posts_per_page' => 3,
		'category__in'   => wp_get_post_categories( get_the_ID() ),
		'post__not_in'   => array( get_the_ID() ),
		'no_found_rows'  => true,
	)
);
if ( $related->have_posts() ) {
	while ( $related->have_posts() ) {
		$related->the_post();
		the_title( '<h3>', '</h3>' );
	}
}
wp_reset_postdata();
the_permalink();
```

## Test

On a single post template print `get_the_ID()` before the loop and after it. With the Wrong version the two numbers differ; with the Right version they are equal.

## Applies to

All classic theme templates and plugin shortcodes that run a secondary query.
