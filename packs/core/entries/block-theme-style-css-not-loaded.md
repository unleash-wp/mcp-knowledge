---
slug: block-theme-style-css-not-loaded
title: "style.css of a block theme is not added to the page by core"
type: guide
status: released
wordpress:
  min: "5.9"
source: "https://developer.wordpress.org/themes/core-concepts/theme-structure/"
summary: "In a block theme, style.css is needed for the theme header, but core does not print its rules on the page. Enqueue it yourself or move the styles into theme.json and block styles."
fix: "Enqueue get_stylesheet_uri() on wp_enqueue_scripts, or use theme.json and wp_enqueue_block_style for the styles."
aliases: ["style.css not loading", "block theme css missing", "style.css header only", "get_stylesheet_uri", "enqueue theme stylesheet", "block theme custom css file", "theme css not applied"]
updated: 2026-12-20
---

## Why

An AI often writes CSS into the `style.css` of a block theme and expects it on the site. That file is required, because a theme without it is not valid and WordPress reads the theme name and version from its header. But in the WordPress 7.2 source the only place that builds the URL of this file is `get_stylesheet_uri()`, and the only core code that calls it is `bloginfo( 'stylesheet_url' )`. No core function enqueues it. A classic theme has the same rule: it enqueues its own `style.css`.

The styles a block theme needs most should not live there. Colors, fonts, spacing and element styles belong in `theme.json`, which core turns into a global stylesheet. CSS for one block belongs in a file added with `wp_enqueue_block_style()`, see `block-theme-enqueue-block-style`. Use a plain enqueue only for the rest.

## Right

```php
<?php
add_action(
	'wp_enqueue_scripts',
	function () {
		wp_enqueue_style(
			'acme-style',
			get_stylesheet_uri(),
			array(),
			wp_get_theme()->get( 'Version' )
		);
	}
);
```

## Test

Add a rule such as `body { outline: 3px solid red; }` to `style.css`. Without the code above the front end does not show it. With the code, the page source contains a link to `style.css` with the theme version.

## Applies to

Block themes and classic themes. A child theme has its own `style.css`; see `child-theme-load-parent-style` for the parent.
