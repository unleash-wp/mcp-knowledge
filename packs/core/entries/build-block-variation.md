---
slug: build-block-variation
title: "How to add a block variation"
type: guide
status: released
wordpress:
  min: "6.3"
source: "https://developer.wordpress.org/block-editor/reference-guides/block-api/block-variations/"
summary: "A variation is a named preset of attributes and inner blocks for an existing block; register it in the editor with registerBlockVariation() and give it isActive so the editor can tell it from the plain block."
fix: "Call registerBlockVariation( blockName, { name, title, attributes, innerBlocks, isActive } ) in an editor script that depends on wp-blocks."
aliases: ["block variations", "registerBlockVariation", "isActive variation", "block preset", "variations in block.json"]
updated: 2026-12-20
---

## Why

A variation reuses everything of a block (edit, save, supports) and only changes what a new instance starts with: attributes, inner blocks, title and icon. Users find it in the inserter next to the original block. Give every variation a unique `name`, because the editor needs it to tell variations apart and to unregister one later. Without `isActive` the sidebar shows the original block's title after insertion. `isActive` is either a list of attribute names that must match the variation's values, or a function that receives the block attributes and the variation attributes and returns a boolean. Prefer the list; it compares whole values, so a `className` attribute that can hold other classes needs the function. `scope` decides where the variation is offered: `inserter`, `block` (the placeholder picker of blocks such as Columns) and `transform`. With `isDefault` the variation replaces the block in the inserter, and only the first registered default wins, so unregister another default first with `unregisterBlockVariation()`. For a block of your own, put the same objects in the `variations` field of block.json instead and no script is needed. For a core block the editor script is the way. Labels need `__()` with your text domain. Variations only change starting values, so content that exists in posts stays valid.

## Right

```js
import { registerBlockVariation } from '@wordpress/blocks';
import { __ } from '@wordpress/i18n';

registerBlockVariation( 'core/group', {
	name: 'acme-card',
	title: __( 'Card', 'acme' ),
	description: __( 'A group with a heading and a text.', 'acme' ),
	icon: 'index-card',
	scope: [ 'inserter' ],
	attributes: { className: 'acme-card' },
	innerBlocks: [
		[ 'core/heading', { level: 3, placeholder: __( 'Card title', 'acme' ) } ],
		[ 'core/paragraph', { placeholder: __( 'Card text', 'acme' ) } ],
	],
	isActive: ( blockAttributes ) => blockAttributes.className?.split( ' ' ).includes( 'acme-card' ) ?? false,
} );
```

## Test

Open the inserter and search for Card: the variation must be listed with its title and icon. Insert it and check the heading and paragraph placeholders. With the group selected, the sidebar must name it Card and not Group. Remove the class in the Advanced panel: the name must change back to Group. Search for the plain Group block: it must still be there.

## Applies to

Any registered block, including core blocks. The script loads on `enqueue_block_editor_assets` with `wp-blocks` and `wp-i18n` as dependencies. A variation that only sets style choices is often better as a block style.
