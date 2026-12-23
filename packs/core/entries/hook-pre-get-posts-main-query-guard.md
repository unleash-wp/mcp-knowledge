---
slug: hook-pre-get-posts-main-query-guard
title: "pre_get_posts changes every query unless it checks the main query and the admin"
type: ai-mistake
status: released
wordpress:
  min: "3.3"
source: "https://developer.wordpress.org/reference/hooks/pre_get_posts/"
summary: "A pre_get_posts callback without a guard changes menus, widgets, REST and admin lists; inside the hook is_main_query() the function warns and the query method must be used."
fix: "Test ! is_admin() and $query->is_main_query() (the method), then the page type, and change the query with $query->set()."
aliases: ["pre_get_posts", "is_main_query", "pre_get_posts all queries", "modify main query wordpress", "posts_per_page pre_get_posts", "pre_get_posts admin", "pre_get_posts is_main_query doing_it_wrong"]
updated: 2026-12-20
---

## Why

`WP_Query::get_posts()` fires `pre_get_posts` for every query: the main query, widgets, menus, `get_posts()` calls and block queries. A callback that sets `posts_per_page` or `post_type` without a check changes all of them, including the admin lists. The main query test is `$query->is_main_query()`. The global `is_main_query()` function reports `_doing_it_wrong` inside `pre_get_posts` since 3.7, because it reads the global query, not the one being prepared. Also test that the request is not the admin (`! is_admin()`), because the main query of the posts list screen runs here too, and then the page type with `$query->is_home()` or `$query->is_post_type_archive( 'book' )`. Change values with `$query->set()`.

## Wrong

```php
<?php
add_action( 'pre_get_posts', function ( $query ) {
	if ( is_main_query() ) {                 // Global function: _doing_it_wrong.
		$query->set( 'posts_per_page', 3 );  // Also hits the admin list.
	}
} );
```

## Right

```php
<?php
add_action( 'pre_get_posts', function ( $query ) {
	if ( is_admin() || ! $query->is_main_query() || ! $query->is_post_type_archive( 'book' ) ) {
		return;
	}
	$query->set( 'posts_per_page', 3 );
} );
```

## Test

Open the book archive, a normal page, and the posts list in the dashboard. Only the archive changes. With the wrong code `WP_DEBUG` shows "In pre_get_posts, use the WP_Query->is_main_query() method, not the is_main_query() function".

## Applies to

All `pre_get_posts` callbacks; for query changes that need the SQL use the `posts_clauses` filter with the same guards.
