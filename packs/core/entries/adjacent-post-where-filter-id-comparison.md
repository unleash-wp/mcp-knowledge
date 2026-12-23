---
slug: adjacent-post-where-filter-id-comparison
title: "get_next_post_where and get_previous_post_where: replace the date and the ID"
type: ai-mistake
status: released
topic: plugin-basics
wordpress:
  min: "6.9"
source: "https://make.wordpress.org/core/2025/12/10/adjacent-post-navigation-changes-in-wordpress-6-9-and-compatibility-issues/"
summary: "Since WordPress 6.9 the WHERE clause of get_adjacent_post() also compares p.ID when two posts share a date; a filter that only swaps the date string leaves the old ID in place and the query can return the same post again and again."
fix: "In get_next_post_where and get_previous_post_where replace the post_date and the p.ID comparison with the values of the target post."
aliases: ["get_next_post_where", "get_previous_post_where", "get_adjacent_post", "adjacent post infinite loop", "next previous post filter", "navigate between custom post types", "get_{$adjacent}_post_where", "post navigation loop"]
updated: 2026-12-20
---

## Why

Next and previous links needed a tie-breaker for posts with the same `post_date`, for example drafts published in bulk. Since 6.9 the clause is `(p.post_date > X OR (p.post_date = X AND p.ID > Y))` and the order is by date and then ID. The date appears twice and the post ID once. Code that makes the links point to another post, such as a product to product link in a shop theme, often does `str_replace()` of the current date by the date of the wanted post. After that the date part belongs to the target post but the ID part still belongs to the current one. With equal dates the query returns the current neighbour again and a loop that walks along the posts never ends.

The filters receive `$where`, `$in_same_term`, `$excluded_terms`, `$taxonomy` and the current `$post`. Replace the ID comparison with the ID of the wanted post as well. Keep the work for 6.9 and later in a version check if the plugin also supports older releases, since older WHERE clauses have no ID part.

## Wrong

```php
<?php
add_filter(
	'get_next_post_where',
	function ( $where, $in_same_term, $excluded_terms, $taxonomy, $post ) {
		$target = acme_find_target( $post );
		return str_replace( $post->post_date, $target->post_date, $where );
	},
	10,
	5
);
```

## Right

```php
<?php
add_filter(
	'get_next_post_where',
	function ( $where, $in_same_term, $excluded_terms, $taxonomy, $post ) {
		$target = acme_find_target( $post );
		if ( ! $target instanceof WP_Post ) {
			return $where;
		}
		$where = str_replace( $post->post_date, $target->post_date, $where );
		return preg_replace(
			'/AND p\.ID (<|>) ' . (int) $post->ID . '\)/',
			'AND p.ID $1 ' . (int) $target->ID . ')',
			$where
		);
	},
	10,
	5
);
```

## Test

Bulk publish three drafts so they share one date, then call `get_adjacent_post()` from each one with the filter active. Each call must return a different post and must end. Run it on 6.8 and 6.9 if you support both.

## Applies to

Plugins and themes that filter `get_next_post_where` or `get_previous_post_where`, on WordPress 6.9 and later. The same applies to the generic `get_{$adjacent}_post_where` hook name.
