---
slug: block-styles-in-iframe-editor
title: "Block styles added only through enqueue_block_editor_assets"
type: guide
status: released
wordpress:
  min: "6.3"
source: "https://make.wordpress.org/core/2023/07/18/miscellaneous-editor-changes-in-wordpress-6-3/"
summary: "Styles for block content must come from block.json or the enqueue_block_assets hook, because the iframe editor does not load what enqueue_block_editor_assets adds to the admin page."
fix: "Declare the stylesheet in block.json, or enqueue it on enqueue_block_assets."
aliases: ["Editor Styles", "enqueue_block_editor_assets", "enqueue_block_assets", "missing styles in editor", "iframe Styles", "editorStyle"]
updated: 2026-12-20
---

## Why

Block styles look right on the front end and plain in the editor. The hook `enqueue_block_editor_assets` prints into the admin page, but the content canvas is an iframe that does not inherit those styles. WordPress 6.3 made assets added on `enqueue_block_assets` reach the iframe as well, and the `style` and `editorStyle` fields of block.json are loaded there too. For backward compatibility core copies such a stylesheet into the iframe only when it uses `.editor-styles-wrapper`, `.wp-block` or `.wp-block-*` selectors, and logs a warning. Styles for editor controls outside the canvas still belong on `enqueue_block_editor_assets`, and classic themes use `add_editor_style()`.

## Wrong

```php
<?php
add_action( 'enqueue_block_editor_assets', function () {
	wp_enqueue_style( 'acme-notice-canvas', plugins_url( 'notice.css', __FILE__ ), array(), '1.0.0' );
} );
```

## Right

```php
<?php
add_action( 'enqueue_block_assets', function () {
	if ( ! is_admin() ) {
		return;
	}
	wp_enqueue_style( 'acme-notice-canvas', plugins_url( 'notice.css', __FILE__ ), array(), '1.0.0' );
} );
```

## Test

Open the editor in the iframe mode and inspect the canvas: the stylesheet link must be present inside the iframe document. Compare the block's look in the editor with the front end.

## Applies to

Plugins and themes that style block content in the editor. Prefer `editorStyle` or `style` in block.json for styles that belong to one block.
