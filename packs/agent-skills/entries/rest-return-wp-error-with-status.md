---
slug: rest-return-wp-error-with-status
title: "REST callback ends the request itself or returns an error without a status"
type: guide
status: released
wordpress:
  min: "4.7"
source: "https://developer.wordpress.org/rest-api/extending-the-rest-api/adding-custom-endpoints/"
summary: "A REST callback returns data or a WP_Error with a status in its data; wp_send_json functions end the request early and a WP_Error without a status answers 500."
fix: "Return rest_ensure_response( $data ) or new WP_Error( $code, $message, array( 'status' => 4xx ) )."
aliases: ["WP_Error status", "REST error", "wp_send_json_error REST", "wp_die REST", "HTTP status code", "rest_ensure_response"]
updated: 2026-12-20
---

## Why

The REST server builds the response after the callback returns: it applies `rest_post_dispatch`, adds headers, handles `_fields` and `_embed` and encodes the result. `wp_send_json_error()` and `wp_die()` print and exit before any of that runs. A `WP_Error` is turned into a response by `rest_convert_error_to_response()`, which uses the `status` entry of the error data and falls back to 500, so a plain "not found" error without a status looks like a server fault to every client.

## Wrong

```php
<?php
function acme_get_book( $request ) {
	$book = acme_find_book( $request['id'] );
	if ( ! $book ) {
		wp_send_json_error( 'Not found', 404 );
	}
	return $book;
}
```

## Right

```php
<?php
function acme_get_book( $request ) {
	$book = acme_find_book( $request['id'] );
	if ( ! $book ) {
		return new WP_Error( 'acme_book_not_found', __( 'Book not found.', 'acme' ), array( 'status' => 404 ) );
	}
	return rest_ensure_response( $book );
}
```

## Test

Request a missing id and expect 404 with the code `acme_book_not_found` in the JSON body. Remove the status from the error and confirm that the answer becomes 500.

## Applies to

All REST callbacks and permission callbacks. Use `rest_authorization_required_code()` for authorization errors so logged-in and logged-out callers get 403 and 401.
