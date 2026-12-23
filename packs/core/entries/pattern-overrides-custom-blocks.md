---
slug: pattern-overrides-custom-blocks
title: "Pattern Overrides for custom blocks: any bindable attribute works"
type: change
status: released
wordpress:
  min: "7.0"
source: "https://make.wordpress.org/core/2026/03/16/pattern-overrides-in-wp-7-0-support-for-custom-blocks/"
summary: "From WordPress 7.0 any block attribute that supports Block Bindings also supports Pattern Overrides, including attributes of custom blocks; bound values reach render_callback and, for simple static markup, are written into the saved HTML."
fix: "Add the custom block's attributes with the block_bindings_supported_attributes filter; add a render_callback or render_block filter for static blocks whose markup core cannot rewrite."
aliases: ["pattern overrides", "pattern overrides custom block", "synced pattern override attribute", "block_bindings_supported_attributes custom block", "core/pattern-overrides", "overrides custom block"]
updated: 2026-12-20
---

## Why

Pattern Overrides let an instance of a synced pattern change chosen attributes. Before 7.0 only a short list of core blocks took part. Now the list of attributes that support Block Bindings is also the list for overrides, so a custom block joins by adding its attributes to that list. See the entry on supported attributes for the filter.

Core makes the bound value appear in the output. In a dynamic block the bound attributes arrive in `render_callback`. In a static block core uses the HTML API to find attributes with a `html`, `rich-text` or `attribute` source by their selectors in the saved markup and replaces the values. This works for simple selectors. A static block with attributes that have no source, or with selectors the HTML API cannot read yet, needs a `render_callback` or a `render_block` filter that puts the value in. Test with a real override, not only the editor preview.

## Right

```php
<?php
add_filter(
	'block_bindings_supported_attributes_acme/card',
	function ( $attributes ) {
		$attributes[] = 'title';
		return $attributes;
	}
);
```

## Test

Put the block in a synced pattern, enable overrides for the title in the pattern editor, change the title in a post that uses the pattern and view the front end: the new title is printed. Repeat for a block with an unsourced attribute and check that your callback prints it.

## Applies to

Plugins with custom blocks on WordPress 7.0 and later. The filters themselves are described in the entry on supported attributes.
