---
slug: classic-theme-query-posts-main-query
title: "query_posts() in a template instead of the pre_get_posts action"
type: ai-mistake
status: released
wordpress:
  min: "3.3"
source: "https://developer.wordpress.org/reference/functions/query_posts/"
summary: "query_posts() replaces the global main query after it already ran, so the page runs the query twice and breaks pagination and conditional tags; change the main query on pre_get_posts and use WP_Query for extra lists."
fix: "Hook pre_get_posts, check is_admin() and $query->is_main_query(), and set the query variables there."
aliases: ["query_posts", "pre_get_posts", "is_main_query", "change posts per page", "modify main loop", "wp_reset_query", "exclude category from home", "posts_per_page home"]
updated: 2026-12-20
---

## Why

By the time a template runs, WordPress has already fetched the posts for the URL. `query_posts()` creates a new `WP_Query`, puts it in `$GLOBALS['wp_query']`, and runs a second database query. The conditional tags then follow the new query, the page number handling gets confused, and the template has to call `wp_reset_query()` afterward.

To change what the main loop shows, set the variables before the query runs. `pre_get_posts` receives the `WP_Query` object by reference. Check `is_admin()` and `$query->is_main_query()` first, otherwise you change every query on the site, including the admin lists and menus. For an extra list in a template use a `WP_Query` object of your own.

## Wrong

```php
<?php
// index.php
query_posts( array( 'posts_per_page' => 5, 'cat' => -4 ) );
while ( have_posts() ) {
	the_post();
}
wp_reset_query();
```

## Right

```php
<?php
add_action(
	'pre_get_posts',
	function ( $query ) {
		if ( is_admin() || ! $query->is_main_query() || ! $query->is_home() ) {
			return;
		}
		$query->set( 'posts_per_page', 5 );
		$query->set( 'category__not_in', array( 4 ) );
	}
);
```

## Test

Log the SQL queries (the `SAVEQUERIES` constant) and open the blog index: the Right version runs one posts query, the Wrong version two. Open page 2 of the index and check that it shows posts 6 to 10 and that the next link works.

## Applies to

Classic themes and plugins that change the main loop. The guards for `pre_get_posts` are explained in the entry on the main query guard (hook-pre-get-posts-main-query-guard); a secondary list in a template is covered by the entry on wp_reset_postdata().
