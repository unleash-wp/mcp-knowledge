---
slug: hook-admin-init-runs-on-ajax-and-post-requests
title: "admin_init also runs for admin-ajax.php and admin-post.php, so it is not a test for 'an admin page'"
type: ai-mistake
status: released
wordpress: {}
source: "https://developer.wordpress.org/reference/hooks/admin_init/"
summary: "Code on admin_init runs for every request to wp-admin, including admin-ajax.php and admin-post.php, also for logged out visitors who use nopriv actions."
fix: "Check the user and the request kind inside the callback, use current_screen or a page-specific hook for screen logic, and never treat admin_init as proof of a logged-in admin."
aliases: ["admin_init runs on frontend ajax", "admin_init admin-ajax", "admin_init not only admin pages", "admin_init redirect breaks ajax", "is_admin ajax", "admin-post hook", "DOING_AJAX"]
updated: 2026-12-20
---

## Why

`wp-admin/admin-ajax.php` and `wp-admin/admin-post.php` both call `do_action( 'admin_init' )`, and `is_admin()` is true for them. Public AJAX handlers (`wp_ajax_nopriv_*`) are therefore reached from the front end through the admin path, for visitors who are not logged in. A callback on `admin_init` that redirects non-admins, outputs notices or does heavy work affects those requests: a front end form that posts to admin-ajax breaks because the redirect replaced its JSON answer. Neither `is_admin()` nor `admin_init` means a person is looking at a dashboard page. Add capability checks, return early for `wp_doing_ajax()`, for cron and for `admin-post.php` (check `$pagenow`), and attach screen logic to `current_screen` or `load-{$page}`.

## Wrong

```php
<?php
add_action( 'admin_init', function () {
	if ( ! current_user_can( 'edit_posts' ) ) {
		wp_safe_redirect( home_url() ); // Also hits a public admin-ajax.php request.
		exit;
	}
} );
```

## Right

```php
<?php
add_action( 'admin_init', function () {
	global $pagenow;
	if ( wp_doing_ajax() || wp_doing_cron() || 'admin-post.php' === $pagenow ) {
		return;
	}
	if ( ! current_user_can( 'edit_posts' ) ) {
		wp_safe_redirect( home_url() );
		exit;
	}
} );
```

## Test

Send a public AJAX request and a public `admin-post.php` request with an `admin_post_nopriv_` action as a logged-out visitor. The wrong version answers with a redirect; the right one reaches the handler. In the core source `admin-ajax.php` line 45 and `admin-post.php` line 27 call `do_action( 'admin_init' )`.

## Applies to

Plugins that block, redirect or print output from `admin_init`.
