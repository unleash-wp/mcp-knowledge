---
slug: ability-read-failure-not-empty-result
title: "Ability turns a failed read into an empty result"
type: guide
status: released
wordpress:
  min: "6.9"
source: "https://github.com/WordPress/wordpress-develop/blob/6a222c3a55efc98072b6acfed96ddabc0eb531d1/src/wp-includes/http.php"
summary: "A query ability must return a WP_Error when its data source fails; an empty list means no matches, and callers act on it, for example by creating the missing record."
fix: "Check is_wp_error() and the response code before reading the body, and return the error."
aliases: ["empty result", "empty list", "wp_remote_get error", "is_wp_error", "last_error", "error instead of empty"]
updated: 2026-12-20
---

## Why

A caller reads an empty list as "nothing exists" and may create the record, which duplicates it when the read only failed. `wp_remote_get()` returns a `WP_Error` on failure, and `wp_remote_retrieve_body()` then returns an empty string, so code that decodes the body without a check ends with an empty array. The same holds for database reads where `$wpdb->last_error` is set. Real empty results stay successful calls with the declared shape and an empty array.

## Wrong

```php
<?php
function acme_list_invoices() {
	$response = wp_remote_get( 'https://api.example.com/invoices' );
	$items    = json_decode( wp_remote_retrieve_body( $response ), true );
	return array( 'items' => is_array( $items ) ? $items : array() );
}
```

## Right

```php
<?php
function acme_list_invoices() {
	$response = wp_remote_get( 'https://api.example.com/invoices' );
	if ( is_wp_error( $response ) ) {
		return $response;
	}
	$code = wp_remote_retrieve_response_code( $response );
	if ( $code < 200 || $code >= 300 ) {
		return new WP_Error( 'acme_invoices_unavailable', __( 'The invoice service did not answer. Try again later.', 'acme' ) );
	}
	$items = json_decode( wp_remote_retrieve_body( $response ), true );
	if ( ! is_array( $items ) ) {
		return new WP_Error( 'acme_invoices_invalid', __( 'The invoice service sent an unreadable answer.', 'acme' ) );
	}
	return array( 'items' => $items );
}
```

## Test

Block the host or return a 500 from a stub and run the ability. It must return an error with a code, not an empty list. With a working source and no matches it must return an empty `items` array.

## Applies to

Abilities that list or look up data from remote services, files or tables.
