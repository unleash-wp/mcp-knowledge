---
slug: wpdb-direct-query-without-cache-or-api
title: "Direct $wpdb query for data that a WordPress function or the object cache should serve"
type: ai-mistake
status: released
wordpress:
  min: "2.0"
source: "https://developer.wordpress.org/reference/classes/wpdb/"
summary: "$wpdb runs every call against the database; it keeps no cache. Use the WordPress function for posts, meta and options, and wrap a needed custom query in wp_cache_get() and wp_cache_set()."
fix: "Prefer get_posts(), WP_Query, get_post_meta() or get_option(); for a custom table read through wp_cache_get(), fill with wp_cache_set(), and wp_cache_delete() when you write."
aliases: ["direct database call", "DirectDatabaseQuery", "NoCaching", "Plugin Check direct database query", "wpdb get_results cache", "wp_cache_get wp_cache_set", "wp_cache_delete", "wpdb select posts", "custom query cache", "direct db"]
updated: 2026-12-20
---

## Why

An AI reaches for `$wpdb->get_results( "SELECT ... FROM {$wpdb->posts} ..." )` because it is short. Plugin Check and the coding standards report the call as a direct database call without caching. Two things go wrong: core already has a function that does the same work, and the result is read again on every request. In the WordPress 7.2 source `class-wpdb.php` does not call the cache functions, so each `get_results()`, `get_var()` or `get_row()` goes to the database.

Core functions return data from the object cache and keep the cache correct when data changes. Use `get_posts()` or `WP_Query` for posts, `get_post_meta()` for post meta, `get_option()` for options, and `get_userdata()` for users. A custom table has no such function, so the query stays, but it should read from the cache first: `wp_cache_get( $key, $group )` returns `false` on a miss, then run the query and store the result with `wp_cache_set( $key, $data, $group, $expire )`. Delete the entry with `wp_cache_delete( $key, $group )` whenever the code inserts, updates or deletes rows of that table.

Without a persistent object cache plugin the cache lives only for one request, so it still saves repeated reads inside a request but not between requests. For data that may be a little old and is expensive, a transient is the next step; see `performance-transient-without-expiration`. The query itself must still use `$wpdb->prepare()`; see `unprepared-query`.

## Wrong

```php
<?php
global $wpdb;
$rows = $wpdb->get_results(
	$wpdb->prepare( "SELECT id, label FROM {$wpdb->prefix}acme_items WHERE owner_id = %d", $owner_id )
);
```

## Right

```php
<?php
global $wpdb;
$cache_key = 'owner_' . $owner_id;
$rows      = wp_cache_get( $cache_key, 'acme_items' );

if ( false === $rows ) {
	$rows = $wpdb->get_results(
		$wpdb->prepare( "SELECT id, label FROM {$wpdb->prefix}acme_items WHERE owner_id = %d", $owner_id )
	);
	wp_cache_set( $cache_key, $rows, 'acme_items', HOUR_IN_SECONDS );
}
// After any insert, update or delete for this owner:
// wp_cache_delete( $cache_key, 'acme_items' );
```

## Test

Run Plugin Check on the Wrong code: it reports a direct database call without caching. Run the code twice in one request with query logging on (`SAVEQUERIES`): the Wrong code runs the SELECT twice, the Right code once. Change a row, call `wp_cache_delete()`, and check that the next read returns the new row. Plugin Check keeps the direct query warning (`WordPress.DB.DirectDatabaseQuery.DirectQuery`) on the Right code too, because the query is still there; the cache removes the repeated read, not the warning, so keep it and explain it with a short ignore comment on that line.

## Applies to

Plugins that read their own tables or run queries that no core function covers. Writes with `$wpdb->insert()`, `update()` and `delete()` are expected for custom tables; they still need the cache entry deleted.
