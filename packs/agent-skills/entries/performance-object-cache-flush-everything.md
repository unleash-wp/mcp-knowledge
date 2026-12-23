---
slug: performance-object-cache-flush-everything
title: "Flushing the whole object cache to invalidate your own data"
type: guide
status: released
wordpress:
  min: "6.1"
source: "https://developer.wordpress.org/reference/functions/wp_cache_flush_group/"
summary: "wp_cache_flush() empties the cache for everything that shares it, so invalidate your own entries by group or by key and check that flushing a group is supported."
fix: "Delete the keys you own, or flush your own group after checking wp_cache_supports( 'flush_group' )."
aliases: ["wp_cache_flush", "wp_cache_flush_group", "clear cache", "invalidate object cache", "cache stampede", "Redis flush", "cache group", "cache", "caching", "stale content", "old content", "cache not updating"]
updated: 2026-12-20
---

## Why

With a persistent object cache, one flush removes the data of every plugin, the theme and, on multisite, usually every site that uses the same cache. The next requests all miss at once and rebuild their data together, which shows up as a load spike. A plugin that calls `wp_cache_flush()` when its own setting changes causes that for all the others.

Since WordPress 6.1 a group can be flushed alone with `wp_cache_flush_group()`, but not every drop-in implements it. Core asks callers to check `wp_cache_supports( 'flush_group' )` first. Without a persistent cache the cache lives for one request, so the mistake only appears on sites that have one.

## Wrong

```php
<?php
function acme_after_settings_saved() {
	// Empties the cache of every plugin and, on multisite, of other sites too.
	wp_cache_flush();
}
```

## Right

```php
<?php
function acme_after_settings_saved() {
	if ( wp_cache_supports( 'flush_group' ) ) {
		wp_cache_flush_group( 'acme' );
		return;
	}
	// Fallback: delete the keys this plugin knows about.
	wp_cache_delete( 'rates', 'acme' );
	wp_cache_delete( 'menu', 'acme' );
}
```

## Test

Run the code on a site with a persistent cache drop-in. Store a value from another plugin, change the setting, and confirm that the other value is still cached while the plugin's own entries are rebuilt.

## Applies to

Plugins and themes that use `wp_cache_set()` with their own group, on WordPress 6.1 and later for group flushing. Operations staff flushing from the command line face the same load effect and should do it outside peak traffic.
