---
slug: performance-transient-without-expiration
title: "Transient saved without an expiration"
type: guide
status: released
wordpress:
  min: "2.8"
source: "https://developer.wordpress.org/reference/functions/set_transient/"
summary: "A transient saved without an expiration is autoloaded on sites without a persistent object cache and never expires, so always pass a lifetime."
fix: "Pass an expiration in seconds as the third argument of set_transient()."
aliases: ["set_transient", "transient never expires", "transient expiration", "autoload transient", "cache without expiration", "cache", "caching", "cache result", "stale content", "old content"]
updated: 2026-12-20
---

## Why

Without a persistent object cache, a transient is a row in the options table. When the expiration is 0 (the default), core stores the value with autoload on and adds no timeout row. The value is then read on every request and is never removed by the expiry cleanup. A response cache of a few hundred kilobytes written this way becomes part of every page load, and a stale value stays until code deletes it. With a persistent object cache the same call writes to the cache and the issue does not appear, which hides the mistake on development setups that have one.

## Wrong

```php
<?php
$data = get_transient( 'acme_remote_stats' );
if ( false === $data ) {
	$data = acme_fetch_stats();
	// No lifetime: autoloaded and kept forever.
	set_transient( 'acme_remote_stats', $data );
}
```

## Right

```php
<?php
$data = get_transient( 'acme_remote_stats' );
if ( false === $data ) {
	$data = acme_fetch_stats();
	// A lifetime stores the value without autoload.
	set_transient( 'acme_remote_stats', $data, 15 * MINUTE_IN_SECONDS );
}
```

## Test

Run the code on a site without an object cache drop-in. Afterwards the options table must hold a timeout row for the transient and the value row must have autoload off. Call the function a second time and confirm that the cached value is used.

## Applies to

All code that calls `set_transient()` or `set_site_transient()`. Sites with a persistent object cache store transients in the cache, but the code should still carry a lifetime because the code cannot know which setup it will run on.
