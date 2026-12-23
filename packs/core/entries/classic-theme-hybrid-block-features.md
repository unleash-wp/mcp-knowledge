---
slug: classic-theme-hybrid-block-features
title: "Hybrid theme: add block editor features to a classic theme step by step"
type: guide
status: released
wordpress:
  min: "6.1"
source: "https://developer.wordpress.org/reference/functions/add_theme_support/"
summary: "A classic theme can opt in to block features one at a time: theme.json for presets and styles, add_theme_support( 'block-template-parts' ) for editable template parts, editor styles, and block styles on demand, without switching to a block theme."
fix: "Add theme.json first, then opt in to the supports you need on after_setup_theme; keep header.php and footer.php until you replace them with template parts."
aliases: ["hybrid theme", "block-template-parts", "theme.json classic theme", "editor-styles", "wp-block-styles", "responsive-embeds", "align-wide", "classic theme block editor", "classic theme to block theme", "template parts classic theme", "add_editor_style"]
updated: 2026-12-20
---

## Why

A theme does not have to choose between PHP templates and the Site Editor. `theme.json` works in a classic theme: it can define the color palette, font sizes, spacing and layout widths, so the editor and the front end share one source and it can replace the older `editor-color-palette` and `editor-font-sizes` supports.

Features that a block theme gets by default must be switched on in a classic theme. A block theme has template parts without any flag; in the 7.2 source the site editor offers its template parts mode to a theme that is not a block theme only when `block-template-parts` is supported, so a classic theme adds it itself with `add_theme_support( 'block-template-parts' )` and can then edit template parts in the Site Editor. Other opt-ins are `editor-styles` with `add_editor_style()` so the editor shows the theme's CSS, `wp-block-styles` for the core block default styles, `responsive-embeds`, `align-wide` and `html5`. All go in one function on `after_setup_theme`.

A template part is shown from PHP with `block_template_part( 'header' )`, once the file `parts/header.html` exists. This makes it possible to move the header first and keep the rest as PHP. A classic theme still needs `index.php`, and `style.css` with its header, and it keeps `wp_head()` and `wp_footer()` in its PHP files; see the entry on those hooks.

## Right

```php
<?php
add_action(
	'after_setup_theme',
	function () {
		add_theme_support( 'block-template-parts' );
		add_theme_support( 'editor-styles' );
		add_theme_support( 'wp-block-styles' );
		add_theme_support( 'responsive-embeds' );
		add_editor_style( 'assets/editor.css' );
	}
);

// header.php, after the file parts/header.html exists:
block_template_part( 'header' );
```

## Test

Add a `theme.json` with `"version": 2` and a palette: the colors show in the editor and the front end. After enabling `block-template-parts` and adding `parts/header.html`, edit the header part in the Site Editor and check that the front end changes.

## Applies to

Classic themes on WordPress 6.1 and later that move toward blocks. A theme with `templates/index.html` is a block theme and works differently.
