---
slug: performance-remote-request-without-cache
title: "Remote request on every page load"
type: guide
status: released
wordpress:
  min: "2.8"
source: "https://developer.wordpress.org/plugins/http-api/"
summary: "A remote request made on every page load ties page speed to another server, so cache the result and set a short timeout."
fix: "Cache the response in a transient with a lifetime and pass a short timeout to the HTTP API call."
aliases: ["slow wp_remote_get", "external request", "http_request_timeout", "cache API call", "remote request cache", "TTFB external API", "cache", "caching", "cache result", "slow request"]
updated: 2026-12-20
---

## Why

A page that waits for a remote API is as slow as that API. The HTTP API gives each request five seconds by default, and `http_request_timeout` can change that default. A single slow or failing service then delays every visitor, and a failing one repeats the delay on each request because nothing is stored. Query Monitor and the profiling commands list these calls with their time.

## Wrong

```php
<?php
function acme_get_rates() {
	// Blocks the page for up to five seconds on every request.
	$response = wp_remote_get( 'https://api.example.com/rates' );
	return json_decode( wp_remote_retrieve_body( $response ), true );
}
```

## Right

```php
<?php
function acme_get_rates() {
	$rates = get_transient( 'acme_rates' );
	if ( false !== $rates ) {
		return $rates;
	}
	$response = wp_remote_get( 'https://api.example.com/rates', array( 'timeout' => 2 ) );
	if ( is_wp_error( $response ) || 200 !== wp_remote_retrieve_response_code( $response ) ) {
		// Remember the failure briefly so the next requests do not wait again.
		set_transient( 'acme_rates', array(), MINUTE_IN_SECONDS );
		return array();
	}
	$rates = json_decode( wp_remote_retrieve_body( $response ), true );
	set_transient( 'acme_rates', $rates, HOUR_IN_SECONDS );
	return $rates;
}
```

## Test

Load the page twice with the remote service reachable and confirm that only the first load makes the request. Then block the service and confirm that the page still answers quickly and that repeated loads do not retry within the failure window.

## Applies to

Frontend, admin and REST code that calls `wp_remote_get()`, `wp_remote_post()` or `wp_safe_remote_get()` during a request. Work that is heavy or must be fresh belongs in a scheduled event instead of the request path.
