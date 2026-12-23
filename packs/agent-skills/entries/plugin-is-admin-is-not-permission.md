---
slug: plugin-is-admin-is-not-permission
title: "is_admin() used as a permission check"
type: security
status: released
wordpress:
  min: "2.8"
source: "https://developer.wordpress.org/reference/functions/is_admin/"
summary: "is_admin() tells whether the request is for the admin interface, not whether the user is an administrator; admin-ajax.php and admin-post.php count as admin for every visitor."
fix: "Check current_user_can() with the right capability and verify a nonce for state changes."
aliases: ["is_admin", "admin-ajax permission", "is_admin permission", "current_user_can", "wp_ajax_nopriv", "admin check", "check for administrator", "administrators", "admins only", "menu item", "permissions"]
updated: 2026-12-20
---

## Why

`is_admin()` returns true when `WP_ADMIN` is defined, which core does in `wp-admin` screens and also in `admin-ajax.php` and `admin-post.php`. These two endpoints take requests from anonymous visitors, so code guarded only by `is_admin()` runs for them. The function documents that it does not check the user. Use it to keep back-end code off the front end, and use capabilities and nonces to decide who may act.

## Wrong

```php
<?php
add_action( 'init', function () {
	if ( is_admin() && isset( $_POST['acme_reset'] ) ) {
		delete_option( 'acme_settings' );
	}
} );
```

## Right

```php
<?php
add_action( 'admin_post_acme_reset', function () {
	check_admin_referer( 'acme_reset' );
	if ( ! current_user_can( 'manage_options' ) ) {
		wp_die( esc_html__( 'You are not allowed to do this.', 'acme' ), '', array( 'response' => 403 ) );
	}
	delete_option( 'acme_settings' );
	wp_safe_redirect( admin_url( 'options-general.php?page=acme' ) );
	exit;
} );
```

## Test

Send the request to `admin-post.php` without logging in and expect it to be refused with no data changed. Repeat as a subscriber and expect 403.

## Applies to

Any code that decides access with `is_admin()`. The function remains right for loading back-end only code.
