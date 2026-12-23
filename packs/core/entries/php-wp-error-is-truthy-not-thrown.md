---
slug: php-wp-error-is-truthy-not-thrown
title: "WP_Error is a returned object: it is truthy and is never thrown, so check it with is_wp_error()"
type: ai-mistake
status: released
wordpress:
  min: "3.0"
source: "https://developer.wordpress.org/reference/functions/is_wp_error/"
summary: "Functions such as wp_insert_user(), wp_update_post() with the error flag, or wp_remote_get() return a WP_Error object on failure; if ( $result ) is true for it and try/catch does not see it."
fix: "Test the result with is_wp_error() before using it, and read the message with get_error_message()."
aliases: ["WP_Error truthy", "is_wp_error", "try catch WP_Error", "wp_insert_user error", "WP_Error not exception", "get_error_message", "wp_insert_post wp_error"]
updated: 2026-12-20
---

## Why

WordPress reports most failures by returning a `WP_Error` object instead of throwing an exception. An object is always truthy, so `if ( $user_id )` passes for an error, and the code goes on with an object where it expects an integer. A `try`/`catch` around the call catches nothing, because nothing is thrown. Functions that return `int|WP_Error` include `wp_insert_user()` and `wp_update_user()`, and `wp_insert_term()` returns `array|WP_Error`, and `wp_insert_post()` returns it when its `$wp_error` argument is true (otherwise it returns 0). The check is `is_wp_error()`. A model that expects exceptions, as in most PHP frameworks, writes the wrong form.

## Wrong

```php
<?php
try {
	$user_id = wp_insert_user( $userdata );
	update_user_meta( $user_id, 'plan', 'basic' ); // $user_id may be a WP_Error.
} catch ( Exception $e ) {
	// Never reached for a WP_Error.
}
```

## Right

```php
<?php
$user_id = wp_insert_user( $userdata );
if ( is_wp_error( $user_id ) ) {
	return $user_id;
}
update_user_meta( $user_id, 'plan', 'basic' );
```

## Test

Call the function with data that must fail, such as an existing user login. The wrong code goes on with an object; the right code stops with the error message. In PHP, `var_dump( (bool) new stdClass );` prints `bool(true)`.

## Applies to

Every core function whose documentation lists `WP_Error` in `@return`, including HTTP API and REST helper functions.
