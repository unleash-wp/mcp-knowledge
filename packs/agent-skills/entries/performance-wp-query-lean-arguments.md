---
slug: performance-wp-query-lean-arguments
title: "WP_Query that loads more than the code uses"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/reference/classes/wp_query/"
summary: "A query that needs only IDs or no pagination should say so with fields, no_found_rows and the cache arguments, so WordPress skips the extra work."
fix: "Use fields set to ids, no_found_rows, and turn off the meta and term cache priming when the code does not read them."
aliases: ["slow WP_Query", "no_found_rows", "fields ids", "update_post_meta_cache", "get_posts performance", "N+1 query", "optimize query", "slow query", "slow site", "slow database", "database queries"]
updated: 2026-12-20
---

## Why

By default a query loads full post objects, counts all matching rows for pagination and primes the meta and term caches for every result. Code that only checks which posts exist, or that renders a short list without pagination, pays for work it never reads. The counting query in particular grows with the table. The opposite mistake is also costly: reading post meta or terms in a loop after switching the priming off turns one query into one per row.

## Wrong

```php
<?php
$query = new WP_Query( array(
	'post_type'      => 'event',
	'posts_per_page' => 50,
) );
$ids = wp_list_pluck( $query->posts, 'ID' );
```

## Right

```php
<?php
$query = new WP_Query( array(
	'post_type'              => 'event',
	'posts_per_page'         => 50,
	'fields'                 => 'ids',
	'no_found_rows'          => true,
	'update_post_meta_cache' => false,
	'update_post_term_cache' => false,
) );
$ids = $query->posts;
```

## Test

Log the queries with `SAVEQUERIES` or Query Monitor on a development site. The counting query and the meta and term lookups must be gone for this call, and the page must not issue one meta query per result.

## Applies to

`WP_Query` and `get_posts()` calls. Leave `no_found_rows` off where pagination or the total count is shown, and leave the cache arguments on when the loop reads meta or terms. With `fields` set to `ids` the meta and term caches are not primed anyway, so the two cache arguments only matter for full objects. `get_posts()` already sets `no_found_rows` to true.
