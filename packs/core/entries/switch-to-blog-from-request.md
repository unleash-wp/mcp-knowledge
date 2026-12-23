---
slug: switch-to-blog-from-request
title: "switch_to_blog() with a site ID from the request"
type: security
status: released
wordpress:
  min: "4.6"
source: "https://developer.wordpress.org/reference/functions/switch_to_blog/"
summary: "switch_to_blog() checks neither that the site exists nor that the user may touch it, and it returns true every time. Everything after it runs on that site until restore_current_blog() is called."
fix: "Check get_site() and the capability for that site first: current_user_can_for_site() since 6.7, current_user_can_for_blog() before. Call restore_current_blog() in a finally block."
aliases: ["switch_to_blog", "restore_current_blog", "multisite site ID", "blog_id from request", "current_user_can_for_site", "cross site access", "multisite capability"]
signals:
  - match: '\bswitch_to_blog\s*\(\s*(?:absint\s*\(\s*|intval\s*\(\s*|\(int\)\s*)?\$_(?:GET|POST|REQUEST)\b'
    class: context
    language: php
    condition: "Is the site ID used without a capability check for that site?"
contributors: ["WordPress Security Skills by Rizvi (MIT)"]
updated: 2026-12-20
---

## Why

In `ms-blogs.php` the function only sets the database prefix, switches the object cache and fires `switch_blog`. It does not look up the site or ask who is calling, and it returns `true` whatever you pass. An administrator of one site who can name another site's ID reads or writes that site's options and posts. If `restore_current_blog()` is not called, for example because `wp_send_json_success()` ends the request or an exception is thrown, later code in the same request keeps working on the wrong site. `current_user_can_for_blog()` is deprecated since WordPress 6.7; `current_user_can_for_site()` replaces it.

## Wrong

```php
<?php
add_action( 'wp_ajax_acme_site_title', 'acme_site_title' );

function acme_site_title() {
	check_ajax_referer( 'acme_site_title' );
	switch_to_blog( absint( $_POST['site_id'] ?? 0 ) );
	update_option( 'blogname', sanitize_text_field( wp_unslash( $_POST['title'] ?? '' ) ) );
	wp_send_json_success();
}
```

## Right

```php
<?php
add_action( 'wp_ajax_acme_site_title', 'acme_site_title' );

function acme_site_title() {
	check_ajax_referer( 'acme_site_title' );
	$site_id = absint( $_POST['site_id'] ?? 0 );
	// current_user_can_for_blog() before 6.7.
	$can = function_exists( 'current_user_can_for_site' ) ? current_user_can_for_site( $site_id, 'manage_options' ) : current_user_can_for_blog( $site_id, 'manage_options' );
	if ( ! get_site( $site_id ) || ! $can ) {
		wp_send_json_error( null, 403 );
	}
	$title = sanitize_text_field( wp_unslash( $_POST['title'] ?? '' ) );
	switch_to_blog( $site_id );
	try {
		update_option( 'blogname', $title );
	} finally {
		restore_current_blog();
	}
	wp_send_json_success();
}
```

## Test

On a network, log in as administrator of site A and send the request with the ID of site B, where you have no role. The wrong version changes the title of site B. The right version answers 403. Call `ms_is_switched()` after the handler's work in a test and expect `false`.

## Applies to

Multisite code that takes a site or blog ID from a request, a REST route or a stored value that users can edit. Looping over `get_sites()` in network admin code needs the same `restore_current_blog()` after each pass.
