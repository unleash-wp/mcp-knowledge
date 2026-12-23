---
slug: block-use-block-props-wrapper
title: "Block wrapper without useBlockProps"
type: guide
status: released
wordpress:
  min: "5.6"
source: "https://developer.wordpress.org/block-editor/reference-guides/block-api/block-supports/"
summary: "Spread useBlockProps() on the root element in edit and useBlockProps.save() in save, otherwise block supports and editor selection do not work."
fix: "Add the props from useBlockProps() and useBlockProps.save() to the root element."
aliases: ["useBlockProps", "Block Wrapper", "block supports not applied", "blockProps save", "block color has no effect", "apiVersion 2 Wrapper"]
updated: 2026-12-20
---

## Why

Since block API version 2 WordPress no longer adds the wrapper itself. `useBlockProps()` returns the classes, styles and data attributes the editor needs to select the block and to show everything switched on under `supports`, such as colors, spacing and alignment. A root element without them looks fine but ignores the sidebar controls, and the block is hard to select. `save()` needs `useBlockProps.save()` for the same reason, so the supports reach the stored markup. Server rendered blocks use `get_block_wrapper_attributes()` instead.

## Wrong

```js
registerBlockType( 'acme/notice', {
	edit: () => <div className="acme-notice">Notice</div>,
	save: () => <div className="acme-notice">Notice</div>,
} );
```

## Right

```js
import { useBlockProps } from '@wordpress/block-editor';

registerBlockType( 'acme/notice', {
	edit: () => <div { ...useBlockProps( { className: 'acme-notice' } ) }>Notice</div>,
	save: () => <div { ...useBlockProps.save( { className: 'acme-notice' } ) }>Notice</div>,
} );
```

## Test

Enable a support in block.json, insert the block and set the control in the sidebar. The root element must get the matching class in the editor and on the front end.

## Applies to

Static and editor-side code of all blocks with apiVersion 2 or 3. The root element only; nested elements use plain markup.
