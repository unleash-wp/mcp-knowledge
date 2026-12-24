---
slug: rest-update-resets-fields-not-sent
title: "A REST update that sends one field sets all other fields back to their defaults"
type: ai-mistake
status: released
wordpress: {}
source: "https://developer.wordpress.org/rest-api/extending-the-rest-api/adding-custom-endpoints/"
summary: "A handler that reuses the sanitizer of a settings form reads a missing key as off or empty, so a request with one field erases the others and still answers 200."
fix: "Start from the stored values and change only the keys that has_param() finds in the request."
aliases: ["partial update REST", "settings reset to default", "has_param", "missing key false checkbox", "REST PATCH options overwritten"]
updated: 2026-12-24
---

## Why

A browser leaves out a checkbox that is not ticked, so the code for a settings form reads a missing key as `false`. That is right for a form, which always sends all of its fields. A REST client may send only what it wants to change. When the same code handles both, every field that the client did not name is written back as empty. The answer is still a success, so the loss is noticed much later.

## Wrong

```php
<?php
function my_plugin_update_settings( WP_REST_Request $request ) {
	$settings = array(
		'title'  => sanitize_text_field( $request['title'] ?? '' ),
		'active' => ! empty( $request['active'] ),
	);
	update_option( 'my_plugin_settings', $settings );
	return rest_ensure_response( $settings );
}
```

## Right

```php
<?php
function my_plugin_update_settings( WP_REST_Request $request ) {
	$settings = wp_parse_args(
		get_option( 'my_plugin_settings', array() ),
		array( 'title' => '', 'active' => false )
	);
	if ( $request->has_param( 'title' ) ) {
		$settings['title'] = sanitize_text_field( $request['title'] );
	}
	if ( $request->has_param( 'active' ) ) {
		$settings['active'] = rest_sanitize_boolean( $request['active'] );
	}
	update_option( 'my_plugin_settings', $settings );
	return rest_ensure_response( $settings );
}
```

## Test

Store a title and `active` as true, then send a request that holds only a new title. The wrong code also turns `active` off. The right code keeps it, and a request with `active` as false still turns it off.

## Applies to

Callbacks of `register_rest_route()` that update stored settings or records. The route still needs its own `permission_callback`. An argument with a `default` in the route counts as present, so leave the default out for these fields.
