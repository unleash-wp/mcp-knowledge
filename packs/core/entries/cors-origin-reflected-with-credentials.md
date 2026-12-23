---
slug: cors-origin-reflected-with-credentials
title: "Request Origin copied into Access-Control-Allow-Origin"
type: security
status: released
wordpress:
  min: "3.5"
source: "https://developer.wordpress.org/reference/functions/is_allowed_http_origin/"
summary: "Sending the Origin header of the request back as Access-Control-Allow-Origin, together with Access-Control-Allow-Credentials: true, lets any website read answers meant for the logged-in user."
fix: "Use is_allowed_http_origin() and send the header only for an origin on the allowed list."
aliases: ["CORS", "Access-Control-Allow-Origin", "HTTP_ORIGIN", "get_http_origin", "allowed_http_origins", "Allow-Credentials", "cross origin", "CORS misconfiguration"]
signals:
  - match: '\bheader\s*\(\s*[''"]Access-Control-Allow-Origin:\s*[''"]\s*\.\s*\$_SERVER\s*\[\s*[''"]HTTP_ORIGIN[''"]\s*\]'
    class: context
    language: php
    condition: "Is the header sent for every origin, together with Allow-Credentials true?"
contributors: ["WordPress Security Skills by Rizvi (MIT)"]
updated: 2026-12-20
---

## Why

The browser lets a page from another site read a response only if the server names that site in `Access-Control-Allow-Origin`. With `Access-Control-Allow-Credentials: true` the browser also sends the visitor's cookies. A server that repeats whatever Origin it receives therefore says yes to every site. Whether the cookies are sent depends on browser and cookie settings, so do not rely on that. WordPress itself does this for REST responses: `rest_send_cors_headers()` sends the Origin it finds, and the REST API protects cookie sessions with the `X-WP-Nonce` header, which a foreign page cannot get. A custom endpoint has no such second factor unless you add one. `is_allowed_http_origin()` returns the origin only when it is in `get_allowed_http_origins()`, which holds the site's own admin and home hosts and can be extended with the `allowed_http_origins` filter.

## Wrong

```php
<?php
add_action( 'wp_ajax_acme_export', 'acme_export' );

function acme_export() {
	header( 'Access-Control-Allow-Origin: ' . $_SERVER['HTTP_ORIGIN'] );
	header( 'Access-Control-Allow-Credentials: true' );
	wp_send_json_success( acme_export_data() );
}
```

## Right

```php
<?php
add_action( 'wp_ajax_acme_export', 'acme_export' );

function acme_export() {
	if ( ! current_user_can( 'export' ) ) {
		wp_send_json_error( null, 403 );
	}
	$origin = is_allowed_http_origin();
	if ( $origin ) {
		header( 'Access-Control-Allow-Origin: ' . $origin );
		header( 'Access-Control-Allow-Credentials: true' );
		header( 'Vary: Origin', false );
	}
	wp_send_json_success( acme_export_data() );
}
```

## Test

Call the endpoint with an `Origin` header that names another site. The wrong version answers with that origin in `Access-Control-Allow-Origin`. The right version sends no CORS headers, and sends them for the site's own origin.

## Applies to

Custom AJAX actions, `admin-post.php` handlers and routes that send CORS headers themselves. A public endpoint without cookies or user data may answer with `*`, but never together with credentials. The list compares scheme and host as text, so add a port or another scheme with the filter.
