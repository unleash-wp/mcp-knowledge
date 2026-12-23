---
slug: icon-svg-allowlist-strips-shapes
title: "Registered icon loses its shapes: wp_register_icon() keeps only a few SVG elements"
type: ai-mistake
status: released
topic: extend-the-editor
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/07/24/registering-and-rendering-svg-icons-in-wordpress-7-1/"
summary: "The SVG of a registered icon is cleaned with wp_kses and a short allowlist: only svg and path and polygon in 7.1, plus rect and circle and stroke attributes in 7.2. Line, polyline, ellipse, g and style are removed without a notice."
fix: "Draw the icon with filled path shapes, put fill on the shapes, and look at the output of wp_get_icon() before shipping."
aliases: ["wp_register_icon content stripped", "icon svg empty", "stroke icon lost", "lucide icon wordpress", "feather icon wp_register_icon", "wp_get_icon currentColor", "icon fill black", "svg g element removed", "wp_get_icon returns empty"]
updated: 2026-12-20
---

## Why

`wp_register_icon()` sanitizes the markup with `wp_kses()` and a fixed list. In 7.1 it keeps `svg`, `path` and `polygon` with a few attributes, and no `stroke`. WordPress 7.2 widens the list to `rect` and `circle` and to the stroke attributes (`stroke`, `stroke-width`, `stroke-linecap`, `stroke-linejoin`, `stroke-miterlimit`, `vector-effect`, `style`). Everything else is dropped silently: `g`, `line`, `polyline`, `ellipse`, `defs`, `title`, and any script or event attribute. Many popular icon sets draw with strokes and `line` or `polyline`; registered as they are, the icon registers fine (`true`) and renders as an empty or partial shape.

A second surprise is color. `wp_get_icon()` returns bare markup. Inside the Icon block a stylesheet sets `fill: currentColor`, but a standalone icon renders in the fill of its shapes, usually black. Add `fill="currentColor"` on the `path`, or give the icon a class with `fill: currentColor`.

The path of a `file_path` icon is checked only on the first read, so a bad file also shows up late, as an empty string.

## Wrong

```php
<?php
wp_register_icon(
	'acme/check',
	array(
		'label'   => __( 'Check', 'acme' ),
		'content' => '<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><g><polyline points="4 12 10 18 20 6"/></g></svg>',
	)
);
```

## Right

```php
<?php
wp_register_icon(
	'acme/check',
	array(
		'label'   => __( 'Check', 'acme' ),
		'content' => '<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path fill="currentColor" d="M9.2 16.2 4.8 11.8l-1.4 1.4 5.8 5.8L21 7.2l-1.4-1.4z"/></svg>',
	)
);
```

## Test

Call `echo esc_html( wp_get_icon( 'acme/check' ) );` after registering. The wrong version prints an `svg` without `g` and `polyline`; the right one prints the `path`. Render both and compare.

## Applies to

Plugins and themes that register icons on WordPress 7.1 and later. `GET /wp/v2/icons` and `/wp/v2/icons/{collection}` return the cleaned markup, and `wp_unregister_icon()` removes one icon.
