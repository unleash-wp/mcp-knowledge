---
slug: frame-headers-on-plugin-pages
title: "Plugin page that a button click changes something on, with no frame protection"
type: security
status: released
topic: permissions
wordpress: {}
source: "https://developer.wordpress.org/reference/functions/send_frame_options_header/"
summary: "Core sends X-Frame-Options and frame-ancestors only for wp-admin and the login screen, so a front end page of a plugin with a confirm button can be framed by another site and clicked through."
fix: "Call send_frame_options_header() on your own front end pages that act on a click, and never remove it from admin_init or login_init."
aliases: ["clickjacking", "X-Frame-Options", "frame-ancestors", "send_frame_options_header", "iframe embed protection", "ui redress", "frame busting", "SAMEORIGIN", "allow embedding plugin page"]
updated: 2026-12-20
---

## Why

A page that sits in a frame of another site can be covered with a decoy, so that a visitor who thinks they click something harmless presses your button. A nonce does not help: the click is real and the nonce is valid. The protection is a response header. Core sends `X-Frame-Options: SAMEORIGIN` and `Content-Security-Policy: frame-ancestors 'self'` through `send_frame_options_header()`, hooked to `admin_init` and `login_init` (`admin-filters.php:48`, `default-filters.php:404`). Nothing sends it for the front end, so a plugin page there, such as an order confirmation, a consent page, an account deletion or an unsubscribe confirmation, has no protection unless the plugin adds it. The Customizer shows the exception done right: it allows framing by its own origin only, with `filter_iframe_security_headers()`. If a page must be embedded on a partner site, name that origin in `frame-ancestors` instead of dropping the header. Removing the core hooks on admin or login screens to make an embed work opens every admin page to framing.

## Wrong

```php
<?php
add_action(
	'template_redirect',
	function () {
		if ( is_page( 'delete-my-data' ) ) {
			acme_render_confirm_button();
			exit;
		}
	}
);
```

## Right

```php
<?php
add_action(
	'template_redirect',
	function () {
		if ( is_page( 'delete-my-data' ) ) {
			send_frame_options_header();
			acme_render_confirm_button();
			exit;
		}
	}
);
```

## Test

Request the page with `curl -I` and look for `X-Frame-Options: SAMEORIGIN` and `Content-Security-Policy: frame-ancestors 'self'`. Put the page in an iframe on another origin: the browser must show it empty.

## Applies to

Front end pages, shortcodes and endpoints of plugins that render a form or button for a state change. Headers must be sent before output. `X-Frame-Options` does not accept a list of origins, so partner embedding needs `Content-Security-Policy: frame-ancestors` with the origin written out. A page cache must serve these headers with the cached page, so check the cached response too.
