---
slug: block-theme-detect-with-wp-is-block-theme
title: "Detect a block theme with wp_is_block_theme(), not with theme.json"
type: ai-mistake
status: released
wordpress:
  min: "5.9"
source: "https://developer.wordpress.org/reference/functions/wp_is_block_theme/"
summary: "A theme is a block theme when it has templates/index.html, whether or not it has a theme.json. Test with wp_is_block_theme() after the theme directories exist, and not before."
fix: "Use wp_is_block_theme() on init or later; do not check for theme.json, the theme name or the Site Editor menu."
aliases: ["is block theme", "check block theme", "wp_is_block_theme", "theme.json exists check", "classic or block theme", "is_block_theme", "block-templates support", "full site editing detect", "FSE check"]
updated: 2026-12-20
---

## Why

An AI looks for `theme.json` or reads the theme name to decide between a block and a classic theme. A classic theme can ship a `theme.json` for presets, see `classic-theme-hybrid-block-features`, so that test says "block theme" for a theme that still uses PHP templates.

`WP_Theme::is_block_theme()` looks for the file `templates/index.html`, and for the old path `block-templates/index.html`. `wp_is_block_theme()` calls it for the active theme. The file is searched with `get_file_path()`, which falls back to the parent theme, so a child theme of a block theme is a block theme too, also when the child has no templates folder.

Call it late enough. If the theme directories are not registered yet, the function calls `_doing_it_wrong()` (since 6.8) and returns `false`. The directories are registered in `wp-settings.php` after must-use plugins load and before regular plugins and the theme's `functions.php` load. So a must-use plugin has to wait for `init` or later. For a theme, `functions.php` and `after_setup_theme` callbacks are late enough. To check a theme that is not the active one, use `wp_get_theme( 'slug' )->is_block_theme()`.

## Wrong

```php
<?php
if ( file_exists( get_stylesheet_directory() . '/theme.json' ) ) {
	// Assumes a block theme.
}
```

## Right

```php
<?php
add_action(
	'init',
	function () {
		if ( wp_is_block_theme() ) {
			// Templates are HTML files in templates/.
		}
	}
);
```

## Test

Activate a classic theme that has a `theme.json`: the Wrong check is true and `wp_is_block_theme()` is false. Switch to a block theme: both are true. Activate a child theme of a block theme with only `style.css`: `wp_is_block_theme()` is true.

## Applies to

Plugins and themes on 5.9 or later. A plugin that only needs one feature can test that feature with `current_theme_supports()`.
