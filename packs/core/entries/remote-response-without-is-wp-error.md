---
slug: remote-response-without-is-wp-error
title: "wp_remote_* response used without checking for WP_Error"
type: ai-mistake
status: released
wordpress:
  min: "2.7"
source: "https://developer.wordpress.org/reference/functions/wp_remote_get/"
summary: "wp_remote_get() returns a WP_Error when the request cannot be made. Reading $response['body'] on it is a fatal error, and wp_remote_retrieve_body() gives an empty string that hides the failure."
fix: "Check is_wp_error() and the status code from wp_remote_retrieve_response_code() before using the body."
aliases: ["is_wp_error", "WP_Error", "wp_remote_get fatal", "Cannot use object of type WP_Error as array", "check HTTP error", "wp_remote_retrieve_body"]
updated: 2026-12-20
---

## Why

A DNS failure, a timeout, a blocked host or a TLS error does not throw. The function returns a `WP_Error` object, which does not implement array access, so `$response['body']` stops the request with `Cannot use object of type WP_Error as array`. The helpers are kinder and worse at the same time: `wp_remote_retrieve_body()` returns `''` for a `WP_Error`, so the failure turns into an empty string and the code carries on with no data. A `404` or `500` answer is not an error either, it is a normal response with a body that is not what you asked for.

## Wrong

```php
<?php
$response = wp_remote_get( 'https://api.example.com/rates' );
$rates    = json_decode( $response['body'], true );
```

## Right

```php
<?php
$response = wp_remote_get( 'https://api.example.com/rates', array( 'timeout' => 10 ) );
if ( is_wp_error( $response ) || 200 !== wp_remote_retrieve_response_code( $response ) ) {
	return null;
}
$rates = json_decode( wp_remote_retrieve_body( $response ), true );
```

## Test

Add `define( 'WP_HTTP_BLOCK_EXTERNAL', true );` to `wp-config.php` and run the code. The wrong version ends with the fatal error above. The right version returns `null`. Then request a URL on your own site that answers 404 and confirm the status check catches it.

## Applies to

Every `wp_remote_get()`, `wp_remote_post()`, `wp_remote_request()` and `wp_safe_remote_*()` call. The status to expect depends on the API, so `200` is only the usual case.
