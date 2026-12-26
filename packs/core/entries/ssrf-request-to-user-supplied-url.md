---
slug: ssrf-request-to-user-supplied-url
title: "Server request to a URL that comes from the user"
type: security
status: released
wordpress:
  min: "4.4"
source: "https://developer.wordpress.org/reference/functions/wp_http_validate_url/"
summary: "wp_remote_get() on a user-supplied URL lets the sender make the server call internal addresses. wp_safe_remote_get() refuses private ranges, but it does not stop DNS changes between check and request."
fix: "Use wp_safe_remote_get() or wp_safe_remote_post(), and allow only the hosts the feature needs."
aliases: ["SSRF", "server side request forgery", "wp_safe_remote_get", "wp_http_validate_url", "169.254.169.254", "user supplied URL fetch", "webhook URL", "import from URL"]
signals:
  - match: '\bwp_remote_(?:get|post|head|request)\s*\(\s*(?:esc_url_raw\s*\(\s*|sanitize_url\s*\(\s*)?(?:wp_unslash\s*\(\s*)?\$_(?:GET|POST|REQUEST)\b'
    class: context
    language: php
    condition: "Is the address taken from the request and not checked against a fixed list of hosts?"
  - match: '\bwp_remote_(?:get|post|head|request)\s*\(\s*(?:esc_url_raw\s*\(\s*|sanitize_url\s*\(\s*)?\$(?!_)\w+'
    class: context
    language: php
    stripStrings: true
    condition: "Does the address in the variable come from the request, without a check against a fixed list of hosts?"
    unless: '^(?![\s\S]*(?:\$_(?:GET|POST|REQUEST)\b|->\s*get_param\s*\())|\b(?:in_array|wp_http_validate_url)\s*\('
    unlessIn: function
contributors: ["WordPress Security Skills by Rizvi (MIT)"]
updated: 2026-12-26
---

## Why

`wp_remote_get()` calls any address the server can reach: the database host, an admin panel on the local network, a cloud metadata service. `wp_safe_remote_get()`, `wp_safe_remote_post()`, `wp_safe_remote_head()` and `wp_safe_remote_request()` set `reject_unsafe_urls`, so the URL goes through `wp_http_validate_url()`, and redirects are requested again with the same arguments and checked again. In WordPress 7.2 that check refuses other schemes than http and https, login data in the URL, ports other than 80, 443 and 8080, and any host that resolves to an IPv4 address in the loopback, private, link-local (`169.254.0.0/16`, which holds the metadata address), shared (`100.64.0.0/10`), multicast, reserved or documentation ranges.

It has limits. The name is looked up for the check and again for the request, so a DNS answer that changes in between is not caught. A host equal to the site's own host skips the address check. The filters `http_request_host_is_external`, `http_allowed_safe_ports` and `http_request_reject_unsafe_urls` can open or close it. Only IPv4 is checked, and a host with no IPv4 record is refused. A list of allowed hosts closes these gaps.

## Wrong

```php
<?php
function acme_import_from_url() {
	check_ajax_referer( 'acme_import' );
	$response = wp_remote_get( esc_url_raw( wp_unslash( $_POST['url'] ?? '' ) ) );
	wp_send_json_success( wp_remote_retrieve_body( $response ) );
}
```

## Right

```php
<?php
function acme_import_from_url() {
	check_ajax_referer( 'acme_import' );
	if ( ! current_user_can( 'manage_options' ) ) {
		wp_send_json_error( null, 403 );
	}
	$url  = isset( $_POST['url'] ) && is_string( $_POST['url'] ) ? esc_url_raw( wp_unslash( $_POST['url'] ) ) : '';
	$host = wp_parse_url( $url, PHP_URL_HOST );
	if ( ! is_string( $host ) || ! in_array( strtolower( $host ), array( 'feeds.example.com' ), true ) ) {
		wp_send_json_error( null, 400 );
	}
	$response = wp_safe_remote_get( $url, array( 'timeout' => 10 ) );
	if ( is_wp_error( $response ) || 200 !== wp_remote_retrieve_response_code( $response ) ) {
		wp_send_json_error( null, 502 );
	}
	wp_send_json_success( wp_remote_retrieve_body( $response ) );
}
```

## Test

Send the loopback address 127.0.0.1 as the URL. The wrong version returns what the local server answers. The right version answers 400 because the host is not in the list. Remove the list check temporarily: `wp_safe_remote_get()` alone must now return a `WP_Error` for that address.

## Applies to

Any request whose address, or part of it, comes from a request, a stored setting that users can change, an uploaded file or a remote response: imports, webhooks that the site sends, link previews, image fetches. Fixed URLs written in your own code are not affected. The body of the answer is untrusted input as well and has to be escaped when printed.
