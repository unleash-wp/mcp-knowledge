---
slug: block-theme-editor-styles
title: "Editor styles in a block theme"
type: guide
status: released
wordpress:
  min: "5.9"
source: "https://developer.wordpress.org/reference/functions/add_editor_style/"
summary: "A block theme already supports editor-styles, so only add_editor_style() with the file is needed to show your CSS in the editor. Core does not add style.css to the editor by itself."
fix: "Call add_editor_style( 'assets/editor.css' ) on after_setup_theme; skip add_theme_support( 'editor-styles' ), which block themes already have."
aliases: ["add_editor_style", "editor-styles", "editor css block theme", "editor-style.css", "editor css missing in editor", "style the editor", "editor-styles support"]
updated: 2026-12-20
---

## Why

In a classic theme, `add_theme_support( 'editor-styles' )` must be called in addition to `add_editor_style()` for the block editor to load the file. A block theme gets `editor-styles` by default: `_add_default_theme_supports()` in `theme.php` adds it when `wp_is_block_theme()` is true, and the docblock of `add_editor_style()` says so. An AI that copies the classic setup adds a call that does nothing.

What a block theme still has to do is name the stylesheet. `add_editor_style()` registers the file for the editor; it also registers the singular `editor-style` support for the classic editor. The path is relative to the theme folder. Core does not load the main `style.css` in the editor, because it does not enqueue that file at all, see `block-theme-style-css-not-loaded`.

Most look and feel should come from `theme.json`, which is used on both the front end and in the editor. Use an editor file only for rules that `theme.json` cannot express. For CSS of a single block, `wp_enqueue_block_style()` reaches the editor too, see `block-theme-enqueue-block-style`.

## Right

```php
<?php
add_action(
	'after_setup_theme',
	function () {
		add_editor_style( 'assets/editor.css' );
	}
);
```

## Test

Add a rule such as `.wp-block-button__link { background: red; }` to `assets/editor.css`. Insert a Button block in the editor: it is red there, and not on the front end.

## Applies to

Block themes on WordPress 5.9 or later. A classic theme must also call `add_theme_support( 'editor-styles' )`; see `classic-theme-hybrid-block-features`.
