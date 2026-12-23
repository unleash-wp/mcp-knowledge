---
slug: http-api-instead-of-raw-curl
title: "Raw curl or file_get_contents used for a remote request"
type: ai-mistake
status: released
wordpress:
  min: "2.7"
source: "https://developer.wordpress.org/plugins/http-api/"
summary: "curl_init() and file_get_contents() on a URL skip the WordPress HTTP API, so the host's proxy, block and timeout settings and test mocks do not apply and a failure comes back as false."
fix: "Call wp_remote_get() or wp_remote_post() with a timeout, and wp_safe_remote_get() when the URL comes from a user."
aliases: ["curl_init", "curl_exec", "file_get_contents URL", "HTTP API", "wp_remote_get", "cURL instead of wp_remote_get", "external request", "external api", "call an api", "remote request", "fetch a url"]
signals:
  - match: '\bcurl_init\s*\('
    class: context
    language: php
    stripStrings: true
    condition: "Is this code inside a WordPress plugin or theme that could use wp_remote_get() or wp_remote_post() instead?"
  - match: '[\''"]sslverify[\''"]\s*=>\s*false\b'
    class: context
    language: php
    condition: "Is the certificate check switched off for a real address and not only for a local test site?"
  - match: '\bCURLOPT_SSL_VERIFY(?:PEER|HOST)\s*,\s*(?:false|FALSE)\b'
    class: context
    language: php
    stripStrings: true
    condition: "Is the certificate check switched off for a real address and not only for a local test site?"
updated: 2026-12-20
---

## Why

The HTTP API is the one place where WordPress and its host decide how a request leaves the server. `WP_HTTP_BLOCK_EXTERNAL` and `WP_ACCESSIBLE_HOSTS` only apply to requests made through it, and so do the `http_request_args` and `pre_http_request` filters that tests and caching plugins use. Raw `curl_exec()` ignores all of them and has no timeout unless you set one, so a slow server can hold a page open until PHP gives up. On failure it returns `false` and the error text has to be read from the handle.

## Wrong

```php
<?php
function acme_fetch_rates() {
	$ch = curl_init( 'https://api.example.com/rates' );
	curl_setopt( $ch, CURLOPT_RETURNTRANSFER, true );
	$body = curl_exec( $ch );
	curl_close( $ch );
	return json_decode( $body, true );
}
```

## Right

```php
<?php
function acme_fetch_rates() {
	$response = wp_remote_get( 'https://api.example.com/rates', array( 'timeout' => 10 ) );
	if ( is_wp_error( $response ) || 200 !== wp_remote_retrieve_response_code( $response ) ) {
		return null;
	}
	return json_decode( wp_remote_retrieve_body( $response ), true );
}
```

## Test

Define `WP_HTTP_BLOCK_EXTERNAL` as `true` in `wp-config.php` and call the function. The wrong version still reaches the server, the right one returns `null` because `wp_remote_get()` answers with a `WP_Error`. Without the constant, point both at a URL that never answers and compare how long each call takes.

## Applies to

Code running inside WordPress. A request to a URL that a user can enter must use `wp_safe_remote_get()` or `wp_safe_remote_post()`, which refuse private addresses. A stand-alone script or a library that has its own HTTP client is not affected.
