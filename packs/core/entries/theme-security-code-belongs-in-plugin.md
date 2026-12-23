---
slug: theme-security-code-belongs-in-plugin
title: "Post types, shortcodes and data code placed in a theme"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/themes/advanced-topics/security/"
summary: "A theme can be switched or deleted at any time. Post types, shortcodes, REST routes, admin pages and anything that writes data belong in a plugin, so the site keeps working and a theme change does not drop features or expose code."
fix: "Move register_post_type(), shortcodes, REST routes and data handling into a plugin; keep the theme to presentation: templates, patterns, theme.json and styles."
aliases: ["functions.php too much", "register_post_type in theme", "shortcode in theme", "theme or plugin", "theme deleted data lost", "custom post type theme", "theme only presentation", "move code to plugin"]
updated: 2026-12-20
---

## Why

WordPress loads `functions.php` only of the active theme. A custom post type that a theme registers is gone the moment the site switches themes: its content stays in the database and shows up nowhere, and its URLs return 404. A shortcode registered in the theme prints as plain text after a switch. The same holds for REST routes, AJAX actions and admin pages. There is also a security side. Code that handles requests and data is code that needs nonces, capability checks and review, and a theme is often replaced by a site owner who never looks inside it. Theme review guidelines for the public directory ask for the same split. Keep the theme to what the visitor sees: templates, template parts, patterns, `theme.json` and style variations. Put the data and request code into a small plugin that the theme may list as a recommended one.

## Wrong

```php
<?php
// functions.php of the theme
add_action( 'init', function () {
	register_post_type( 'acme_event', array( 'public' => true, 'label' => 'Events' ) );
} );
add_shortcode( 'acme_events', 'acme_events_shortcode' );
add_action( 'wp_ajax_acme_save_event', 'acme_save_event' );
```

## Right

```php
<?php
/**
 * Plugin Name: Acme Events
 */
if ( ! defined( 'ABSPATH' ) ) {
	exit;
}
add_action( 'init', function () {
	register_post_type( 'acme_event', array( 'public' => true, 'label' => __( 'Events', 'acme-events' ) ) );
} );
add_shortcode( 'acme_events', 'acme_events_shortcode' );
add_action( 'wp_ajax_acme_save_event', 'acme_save_event' );
```

## Test

Activate another theme. With the code in the theme the events and the shortcode disappear. With the code in the plugin they stay.

## Applies to

Themes, including block themes, whose `functions.php` registers content types, shortcodes, routes, AJAX or admin pages. Small helpers for presentation, such as `add_theme_support()` and style registration, stay in the theme.
