---
slug: build-block-inner-blocks
title: "How to use InnerBlocks with allowed blocks and a template"
type: guide
status: released
wordpress:
  min: "6.6"
source: "https://developer.wordpress.org/block-editor/how-to-guides/block-tutorial/nested-blocks-inner-blocks/"
summary: "Call useInnerBlocksProps() with the wrapper props, allowedBlocks and templateLock in edit, pass template to registerBlockType(), and use useInnerBlocksProps.save() in save so the nested blocks are stored."
fix: "Spread useInnerBlocksProps( useBlockProps(), { allowedBlocks } ) on the wrapper in edit, declare template in registerBlockType(), and spread useInnerBlocksProps.save( useBlockProps.save() ) in save."
aliases: ["InnerBlocks", "useInnerBlocksProps", "nested blocks", "allowedBlocks", "templateLock", "block template"]
updated: 2026-12-20
---

## Why

A container block does not store its children itself: the editor keeps them as inner blocks and the markup of `save()` decides where they go. `useInnerBlocksProps()` merges the wrapper props with the props of the nested area, so one element is both the block and its content area, without an extra wrapper. In `save`, use `useInnerBlocksProps.save()`, or the old `InnerBlocks.Content` component, which prints the children; without it they are lost. `allowedBlocks` limits what the inserter offers inside. `template` is a list of `[ name, attributes, children ]` entries that fills an empty block. From 7.2 it belongs in the settings passed to `registerBlockType()`, and the `template` prop of `useInnerBlocksProps()` logs a deprecation notice. Before 7.2 WordPress ignores the template in the settings and the block starts empty, so pass the same array as the `template` prop there. It is not applied again to blocks that already have children, so a changed template needs a deprecation or a migration for existing posts. `templateLock` is `all` (no insert, move or remove), `insert` (move only), `contentOnly` (text editing only) or `false`. `allowedBlocks` is also a field in block.json since 6.5, which is the better place when the list never changes. Only one inner blocks area fits in a block. Server rendered blocks print the saved children from `$content`.

## Right

```js
import { registerBlockType } from '@wordpress/blocks';
import { useBlockProps, useInnerBlocksProps } from '@wordpress/block-editor';
import { __ } from '@wordpress/i18n';
import metadata from './block.json';

const ALLOWED = [ 'core/heading', 'core/paragraph', 'core/buttons' ];
const TEMPLATE = [
	[ 'core/heading', { level: 3, placeholder: __( 'Card title', 'acme' ) } ],
	[ 'core/paragraph', { placeholder: __( 'Card text', 'acme' ) } ],
];

export function Edit() {
	const innerBlocksProps = useInnerBlocksProps( useBlockProps( { className: 'acme-card' } ), {
		allowedBlocks: ALLOWED,
		templateLock: false,
		// Before 7.2 add: template: TEMPLATE,
	} );
	return <div { ...innerBlocksProps } />;
}

export function save() {
	const innerBlocksProps = useInnerBlocksProps.save( useBlockProps.save( { className: 'acme-card' } ) );
	return <div { ...innerBlocksProps } />;
}

// From 7.2 the template goes here; before 7.2 pass TEMPLATE as the template prop above.
registerBlockType( metadata.name, { edit: Edit, save, template: TEMPLATE } );
```

## Test

Insert the block: a heading and a paragraph must appear as placeholders. Open the inserter inside the block: only the three allowed blocks may be listed. Add a Buttons block, save and reload: the block must show no recovery message and the children must remain. View the front end: the children must sit inside the element with the class `acme-card`. Set `templateLock` to `all` and check that blocks can no longer be added or removed.

## Applies to

Container blocks such as cards, tabs or columns. Declare constants for the lists outside the component so they keep the same reference between renders. Child blocks that only make sense inside the container use `parent` or `ancestor` in their own block.json.
