---
slug: hook-load-order-plugins-loaded-init-wp-loaded
title: "Where code belongs: plugins_loaded, after_setup_theme, init, wp_loaded, wp and template_redirect run in a fixed order"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/plugins/plugin-basics/"
summary: "WordPress loads must-use plugins, plugins, the theme and the request in a fixed order; code on a hook that has not fired or has already fired does not run or finds missing data."
fix: "Register code on the first hook where everything it needs exists: init for post types and taxonomies, after_setup_theme for theme support, wp or template_redirect for decisions about the current page."
aliases: ["plugins_loaded vs init", "after_setup_theme vs init", "wordpress hook order", "wp_loaded", "template_redirect vs wp", "when to register post type", "load order wordpress", "setup_theme"]
updated: 2026-12-20
---

## Why

The core order in `wp-settings.php` is: `muplugins_loaded`, `plugins_loaded`, `setup_theme`, `after_setup_theme`, `init`, `wp_loaded`. For a front end page, `parse_request`, `send_headers`, `wp` (the main query ran) and `template_redirect` follow, then `wp_enqueue_scripts` while the head is printed. Plugin files load before the theme, so at the top of a plugin file and on `plugins_loaded` there is no theme code, no custom post type (core types exist) and no `$wp_query`. Post types, taxonomies and shortcodes go on `init`, theme features on `after_setup_theme`, and questions about the current page, such as `is_singular()`, on `wp` or later. Adding a callback to a hook that has already fired in this request never runs; use `did_action()` to see that.

## Wrong

```php
<?php
add_action( 'plugins_loaded', function () {
	register_post_type( 'book', array( 'public' => true ) ); // Too early.
	if ( is_singular( 'book' ) ) {
		// The query has not run.
	}
} );
```

## Right

```php
<?php
add_action( 'init', function () {
	register_post_type( 'book', array( 'public' => true ) );
} );

add_action( 'template_redirect', function () {
	if ( is_singular( 'book' ) ) {
		// The main query has run.
	}
} );
```

## Test

Log `current_action()` and `did_action( 'init' )` from the callback. In the wrong version `init` has not fired yet; in the right one it has.

## Applies to

Plugins and themes. Block themes and plugins follow the same order; the REST API starts on `rest_api_init`, after `init`.
