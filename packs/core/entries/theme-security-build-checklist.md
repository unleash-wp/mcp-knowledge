---
slug: theme-security-build-checklist
title: "How to build a secure block theme"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/themes/advanced-topics/security/"
summary: "A block theme is mostly HTML and JSON, but its PHP parts run on every request: patterns, functions.php and render filters. Keep the theme to presentation, escape in patterns, keep requests and data out, ship files locally and package only what runs."
fix: "Follow the list: escape in pattern files, no request handling in the theme, local fonts and scripts, no unfiltered_html or SVG shortcuts, a clean package."
aliases: ["secure block theme", "block theme security checklist", "safe theme development", "theme hardening", "how to build a secure theme", "block theme review", "theme security", "theme functions.php safe", "theme before release"]
updated: 2026-12-20
---

## Why

Start from the parts that run code. Pattern files in `patterns/` and any PHP in `functions.php` run for visitors, so print values with `esc_html()`, `esc_attr()` and `esc_url()`, and start `functions.php` with an `ABSPATH` guard. Keep post types, shortcodes, forms, AJAX and REST routes in a plugin: they need nonces and capability checks, and they should survive a theme switch. Where the theme changes block output with `render_block`, set attributes with `WP_HTML_Tag_Processor` and check values against lists. Custom block bindings sources must check who may see a value. Put fonts, images and scripts in the theme folder and declare fonts in `theme.json`. Do not allow SVG uploads for all users and do not hand out `unfiltered_html`. Build the zip from an explicit file list and read the archive before you release it. Each point has its own entry named `theme-security-` followed by the topic.

## Right

```php
<?php
// functions.php: presentation only
if ( ! defined( 'ABSPATH' ) ) {
	exit;
}

add_action( 'wp_enqueue_scripts', function () {
	wp_enqueue_style(
		'acme-theme',
		get_theme_file_uri( 'assets/theme.css' ),
		array(),
		wp_get_theme()->get( 'Version' )
	);
} );

add_action( 'after_setup_theme', function () {
	// Core loads this from the Text Domain header too; the call also covers themes without it.
	load_theme_textdomain( 'acme-theme', get_template_directory() . '/languages' );
} );
```

## Test

Install the theme on a fresh site and switch to another theme: the content stays and nothing breaks. Open a pattern with a tagline that holds a quote and check the markup. List the zip: no hidden files and no build folders. Search the theme for `$_GET`, `$_POST`, `wp_ajax_` and `add_shortcode`: each hit belongs in a plugin.

## Applies to

Block themes and classic themes before a release or a review. The theme check plugin and the Plugin Check tool find part of these points, and the rest needs a reading of the code.
