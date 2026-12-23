---
slug: sensitive-data-in-response
title: "Whole user or database row returned in an AJAX or REST response"
type: security
status: released
wordpress:
  min: "3.5"
source: "https://developer.wordpress.org/rest-api/extending-the-rest-api/modifying-responses/"
summary: "Returning a WP_User or a full table row sends every field to the browser, including the password hash and the email address, to anyone who can call the endpoint."
fix: "Build the response from a list of fields you chose, and check the capability for the record before answering."
aliases: ["information disclosure", "data leak", "wp_send_json get_userdata", "user_pass in response", "sensitive data REST", "exposed user data", "CWE-200", "CWE-201"]
signals:
  - match: '\b(?:wp_send_json(?:_success)?|rest_ensure_response)\s*\(\s*(?:get_userdata|get_user_by|wp_get_current_user)\s*\([^()]{0,80}\)\s*[,)]'
    class: context
    language: php
    condition: "Is the user object sent as a whole instead of a list of chosen fields?"
updated: 2026-12-20
---

## Why

`WP_User` carries the row of the users table in its `data` property, with `user_pass`, `user_email` and `user_activation_key`. When the object is encoded to JSON, those fields go with it. The same happens with `$wpdb->get_row()` results from custom tables, which often hold tokens, notes or contact data that the screen never shows. The browser hides nothing, so the response is the public interface. Fields have to be chosen one by one, and the endpoint needs a check that matches how private the data is.

## Wrong

```php
<?php
add_action( 'wp_ajax_acme_get_member', 'acme_get_member' );

function acme_get_member() {
	check_ajax_referer( 'acme_get_member' );
	$user_id = absint( $_GET['user_id'] ?? 0 );
	wp_send_json_success( get_userdata( $user_id ) );
}
```

## Right

```php
<?php
add_action( 'wp_ajax_acme_get_member', 'acme_get_member' );

function acme_get_member() {
	check_ajax_referer( 'acme_get_member' );
	$user_id = absint( $_GET['user_id'] ?? 0 );
	$user    = get_userdata( $user_id );
	if ( ! $user || ! current_user_can( 'edit_user', $user_id ) ) {
		wp_send_json_error( null, 403 );
	}
	wp_send_json_success(
		array(
			'id'    => $user->ID,
			'name'  => $user->display_name,
			'email' => $user->user_email,
		)
	);
}
```

## Test

Call the endpoint as an allowed user and read the raw JSON. It must hold only the three listed keys, with no `user_pass`. Then call it as a subscriber for another user's ID and expect 403.

## Applies to

AJAX actions, REST callbacks and values printed into scripts with `wp_localize_script()` or `wp_add_inline_script()`. In a REST route, `permission_callback` decides who may call, and `prepare_item_for_response()` or a `schema` limits what goes out. Meta registered with `show_in_rest` appears in every response for that object.
