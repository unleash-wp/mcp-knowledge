---
slug: theme-json-data-filters
title: "Changing theme.json settings from PHP with the wp_theme_json_data filters"
type: guide
status: released
wordpress:
  min: "6.1"
source: "https://developer.wordpress.org/reference/hooks/wp_theme_json_data_theme/"
summary: "Four filters hand a WP_Theme_JSON_Data object to a plugin or theme, one per layer: default, blocks, theme and user; call update_with() with a theme.json array that names a version and return the object."
fix: "Hook wp_theme_json_data_theme (or default, blocks, user), call $theme_json->update_with( array( 'version' => 3, ... ) ) and return $theme_json, instead of printing CSS or rewriting theme.json."
aliases: ["wp_theme_json_data_theme", "wp_theme_json_data_default", "wp_theme_json_data_user", "wp_theme_json_data_blocks", "WP_Theme_JSON_Data", "update_with", "modify theme.json in php", "add color to palette from plugin", "global styles filter"]
updated: 2026-12-20
---

## Why

A plugin that must add a palette color, turn off a setting or set a style for every block theme has two bad options: print CSS in `wp_head` that fights the theme, or edit the theme's `theme.json`, which an update overwrites. Core offers a filter on each layer of the data it merges for global styles: `wp_theme_json_data_default` (core defaults), `wp_theme_json_data_blocks` (data from block types), `wp_theme_json_data_theme` (the active theme) and `wp_theme_json_data_user` (what the site owner saved in the editor). Each callback receives a `WP_Theme_JSON_Data` object. Two methods matter: `update_with( $new_data )` merges an array in theme.json format and returns the same object, and `get_data()` returns the current array so you can read before you write. Return the object, because the resolver checks that the value is still a `WP_Theme_JSON_Data`. The array you pass is a normal theme.json document, so include `'version'` (the current schema is 3) and only the keys you change; unknown keys are dropped by the sanitizing that `WP_Theme_JSON` does. Choose the layer on purpose: a change on the `theme` filter is what the theme would have said and users can override it; the user layer is merged last, so a change there beats what the site owner saved; use it only for a value the owner must not change, never for a default.

## Right

```php
<?php
add_filter(
	'wp_theme_json_data_theme',
	static function ( $theme_json ) {
		return $theme_json->update_with(
			array(
				'version'  => 3,
				'settings' => array(
					'color' => array(
						'custom' => false,
					),
				),
			)
		);
	}
);
```

## Test

Activate a block theme and open the editor: the custom color picker is gone from the color panel while the theme palette stays. Read `wp_get_global_settings( array( 'color', 'custom' ) )` and it returns `false`.

## Applies to

Plugins and themes on WordPress 6.1 and later that change global settings or styles. The merged result is kept for the request, so register the filters early, before global styles are first read.
