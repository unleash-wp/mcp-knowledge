---
slug: transient-miss-not-handled
title: "get_transient() result used without handling a cache miss"
type: ai-mistake
status: released
wordpress:
  min: "2.8"
source: "https://developer.wordpress.org/apis/transients/"
summary: "get_transient() returns false when the value is missing or expired. Using the result as an array gives warnings and empty output, and a loose ! check rebuilds the value whenever it is 0 or an empty string."
fix: "Test with false === $value, rebuild and store the value on a miss, and never rely on a transient being there."
aliases: ["get_transient false", "set_transient", "transient expired", "transient cache miss", "transient regenerate", "empty cache", "cache", "caching", "cache result", "slow query"]
updated: 2026-12-20
---

## Why

A transient is a cache with an expiry date, and the host may drop it earlier, for example when an object cache restarts. `get_transient()` signals a miss with `false`. Code that reads `$data['key']` straight away gets the PHP warning `Trying to access array offset on false`, then `null`, and prints an empty widget until the next request fills the cache. The shortcut `if ( ! $data )` also treats a stored `0`, `''` or `array()` as a miss, so the expensive work repeats on every request.

## Wrong

```php
<?php
function acme_rates() {
	$data = get_transient( 'acme_rates' );
	return $data['eur'];
}
```

## Right

```php
<?php
function acme_rates() {
	$data = get_transient( 'acme_rates' );
	if ( false === $data ) {
		$data = acme_load_rates();
		set_transient( 'acme_rates', $data, HOUR_IN_SECONDS );
	}
	return $data['eur'] ?? null;
}
```

## Test

Run `wp transient delete acme_rates`, then load the page. The wrong version logs the warning with `WP_DEBUG_LOG` on and shows nothing. The right one rebuilds the value, and `wp transient get acme_rates` returns it.

## Applies to

Every `get_transient()` and `get_site_transient()` call. A value that can legitimately be `false` needs a wrapper such as `array( 'value' => false )` so a miss can be told from a stored `false`.
