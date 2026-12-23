---
slug: build-block-style
title: "How to add block styles"
type: guide
status: released
wordpress:
  min: "5.3"
source: "https://developer.wordpress.org/block-editor/reference-guides/block-api/block-styles/"
summary: "Block styles are named choices in the Styles panel; register one in PHP with register_block_style() on init, with a name, a label and inline_style or style_handle, and WordPress adds the class is-style-name."
fix: "Call register_block_style( 'core/quote', array( 'name' => ..., 'label' => ..., 'inline_style' => ... ) ) on init and target .is-style-name in the CSS."
aliases: ["block styles", "block styles panel", "register_block_style", "registerBlockStyle", "is-style class", "unregister_block_style"]
updated: 2026-12-20
---

## Why

A block style is a named choice in the Styles panel of a block. Selecting it only adds the class `is-style-` plus the name to the block wrapper; the look comes from CSS you provide. Register it on the server: with `inline_style` or `style_handle` WordPress loads the CSS in the editor and on the front end, and only on pages that use the block. The JavaScript function `registerBlockStyle()` adds the picker entry but loads no CSS, so you would enqueue the file separately and cover the editor and the front end yourself. For a block of your own, list the choices in the `styles` field of block.json with `name`, `label` and `isDefault`. Since 6.6 `style_data` takes theme.json style rules instead of CSS and also shows up in the Styles section of the site editor, and an array of block names registers one style for several blocks. Name the style in lowercase with dashes, and prefix it with your plugin to avoid clashes. To hide a style use `unregister_block_style()` on `init` with the block name and the style name; run it after the code that registers the style.

## Right

```php
<?php
add_action(
	'init',
	function () {
		register_block_style(
			'core/quote',
			array(
				'name'         => 'acme-callout',
				'label'        => __( 'Callout', 'acme' ),
				'inline_style' => '.wp-block-quote.is-style-acme-callout { border-inline-start: 0.25rem solid currentColor; padding-inline-start: 1rem; }',
			)
		);
	}
);
```

## Test

Insert a Quote block and open the Styles panel: Callout must be listed next to Default. Select it and check the wrapper in the code editor for `is-style-acme-callout` and the rule in the canvas. View the front end: the same look must appear. Switch back to Default: the class must disappear.

## Applies to

Plugins and themes that add choices to existing blocks. The class is the contract: do not rename a style that is already in use, because posts keep the old class. Differences that change attributes or inner blocks, not only CSS, belong in a block variation.
