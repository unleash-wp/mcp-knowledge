---
slug: rest-mass-assignment
title: "Passing the whole request to wp_update_user, wp_insert_post or a loop of update_user_meta"
type: security
status: released
topic: untrusted-input
wordpress:
  min: "5.9"
source: "https://developer.wordpress.org/reference/functions/wp_insert_user/"
summary: "wp_insert_user(), wp_update_user() and wp_insert_post() read special keys such as role, ID, post_author, post_status and meta_input from the array and mostly check no rights for them, so $request->get_params() lets the caller set fields the form never showed."
fix: "Build the array from a fixed list of keys, sanitize each value, and set ID and author yourself; never loop over request keys to write meta."
aliases: ["mass assignment", "get_params wp_update_user", "get_json_params wp_insert_post", "update_user_meta loop request", "role in request body", "meta_input from request", "post_author from request", "wp_capabilities usermeta", "overposting", "CWE-915", "$request->get_params()"]
updated: 2026-12-20
---

## Why

The functions that write users and posts take one array and act on every key they know. `wp_insert_user()` reads `role` and calls `set_role()` on it, and takes `meta_input` as a list of meta keys to write (`wp-includes/user.php`). `wp_insert_post()` reads `ID`, `post_author`, `post_status`, `post_type` and `meta_input`; apart from `assign_terms` for `tax_input` and a rule that empties the slug of a pending post for users who cannot publish, it checks no rights, so status, author and meta are trusted. `WP_REST_Request::get_params()` returns the merged query string, form body, JSON body and URL parameters, so the caller decides which keys exist. A profile route that forwards that array lets a subscriber send `role`, or `ID` of another user. A loop that calls `update_user_meta( $id, $key, $value )` for every key can write the capabilities meta of the user, because roles are stored in user meta.

The form shows three fields, and the code accepts all fields that the function knows. Declaring `args` on the route does not remove undeclared keys from `get_params()`. Read the fields you want one by one, validate them, and add `ID` yourself from the logged-in user or from an ID that passed an owner check (see `object-access-by-id-only`). A route that fetches a URL from the request is covered by `ssrf-request-to-user-supplied-url`, and one that checks a code or password by `login-or-code-check-without-attempt-limit`. Roles come from a fixed list (see `role-or-option-from-request`). For abilities the same mistake appears as input that accepts extra properties, see `ability-input-additional-properties`.

## Wrong

```php
<?php
function acme_update_profile( WP_REST_Request $request ) {
	$data       = $request->get_params();
	$data['ID'] = get_current_user_id();
	$result     = wp_update_user( $data ); // Also accepts role, user_pass, meta_input.

	foreach ( (array) $request->get_param( 'meta' ) as $key => $value ) {
		update_user_meta( get_current_user_id(), $key, $value );
	}
	return is_wp_error( $result ) ? $result : rest_ensure_response( array( 'ok' => true ) );
}
```

## Right

```php
<?php
function acme_update_profile( WP_REST_Request $request ) {
	$data = array( 'ID' => get_current_user_id() );

	$fields = array(
		'first_name'  => 'sanitize_text_field',
		'last_name'   => 'sanitize_text_field',
		'description' => 'sanitize_textarea_field',
	);
	foreach ( $fields as $field => $sanitize ) {
		if ( null !== $request->get_param( $field ) ) {
			$data[ $field ] = $sanitize( (string) $request->get_param( $field ) );
		}
	}

	$result = wp_update_user( $data );
	return is_wp_error( $result ) ? $result : rest_ensure_response( array( 'ok' => true ) );
}
```

## Test

As a subscriber, send the normal fields plus an extra `role` key set to `editor` to the route, using a test site. With the wrong code the role changes; with the right code the response is the same but the role stays `subscriber`. Repeat with `ID` set to another user and with a `meta` key.

## Applies to

REST routes, AJAX handlers and form handlers that write users, posts or meta. The same holds for `wp_insert_post( $_POST )`, and `update_option` in a loop over request keys. Core's own REST controllers read named fields and check rights for each, which is the pattern to copy.
