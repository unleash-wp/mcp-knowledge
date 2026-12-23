---
slug: enqueue-scripts-styles-global-scope
title: "Script or style loaded on every page"
type: guide
status: released
wordpress:
  min: "2.8"
source: "https://developer.wordpress.org/reference/hooks/wp_enqueue_scripts/"
summary: "Enqueue a plugin's script or style only on the pages that use it, otherwise every page pays for it."
fix: "Check the page type, shortcode or block before wp_enqueue_script() and wp_enqueue_style()."
aliases: ["load css on one admin page", "admin_enqueue_scripts hook suffix", "load styles only on my settings page", "css on a single admin screen", "load scripts", "assets only where needed", "load scripts conditionally", "enqueue", "load time", "Performance"]
signals:
  - match: '\bwp_enqueue_(?:script|style)\s*\([^;]{0,300}?(?:\b(?:plugins_url|plugin_dir_url)\s*\(|\b[A-Z][A-Z0-9_]{2,40}_URL\b)'
    class: context
    language: php
    condition: "Is the asset needed on only some pages?"
    stripStrings: true
    unless: '\b(?:is_singular|is_page|is_single|is_front_page|is_home|is_archive|is_post_type_archive|is_tax|is_category|has_shortcode|has_block|get_current_screen)\s*\(|\$hook'
    unlessIn: function
updated: 2026-12-20
---

## Why

Code hooked to `wp_enqueue_scripts` runs on every front-end request. An unconditional enqueue makes every visitor download and run the file, including on pages that never show the feature, which slows loading for no gain. Limit the call with a conditional tag such as `is_singular()`, with `has_shortcode()` or `has_block()` on the current post, or enqueue from the render callback of the block or shortcode that needs the asset. In the admin, use `admin_enqueue_scripts`, which passes the page hook suffix to compare against.

## Wrong

```php
<?php
add_action( 'wp_enqueue_scripts', function () {
	wp_enqueue_script( 'acme-gallery', plugins_url( 'gallery.js', __FILE__ ), array(), '1.0.0', true );
} );
```

## Right

```php
<?php
add_action( 'wp_enqueue_scripts', function () {
	if ( ! is_singular( 'acme_product' ) ) {
		return;
	}
	wp_enqueue_script( 'acme-gallery', plugins_url( 'gallery.js', __FILE__ ), array(), '1.0.0', true );
} );
```

## Test

Open the home page and an archive page with the browser's network panel and confirm that the file is not requested. Open a page that uses the feature and confirm that it is.

## Applies to

Plugin and theme assets that serve one feature. Assets that every page really uses, such as a site-wide stylesheet, may load everywhere.
