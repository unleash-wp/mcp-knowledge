---
slug: build-block-transforms
title: "How to add block transforms to a custom block"
type: guide
status: released
wordpress:
  min: "6.3"
source: "https://developer.wordpress.org/block-editor/reference-guides/block-api/block-transforms/"
summary: "Add a transforms object with from and to lists to the block settings in JavaScript; each block transform names the other blocks and returns a new block from createBlock()."
fix: "Set transforms: { from: [ { type: 'block', blocks, transform } ], to: [ ... ] } in registerBlockType() and build the result with createBlock()."
aliases: ["block transforms", "createBlock", "convert block to another block", "isMultiBlock", "text prefix transform"]
updated: 2026-12-20
---

## Why

Transforms let users switch a block into another one from the toolbar, and let the editor create your block from pasted content or typed text. They live in the client settings, not in block.json. `from` lists how to make your block out of something else, `to` how to turn it into other blocks. A `block` transform names the other blocks and returns a new block from `createBlock( name, attributes, innerBlocks )`. `transform` receives the attributes and inner blocks of the source block, so map each attribute by hand: names and shapes rarely match. `isMatch` hides a transform when the source does not fit. With `isMultiBlock` the first argument becomes an array of attributes, one for each selected block, and you return one block or an array. Other types are `prefix` (text typed at the start of an empty line followed by a space), `enter` (a line that is entered), `files`, `shortcode` and `raw` (pasted HTML). The raw type matches an element by `selector` or `isMatch`. Give an own block the same attribute shapes as the core block when you can, so no content is lost on the way back. Lower `priority` values win.

## Right

```js
import { createBlock, registerBlockType } from '@wordpress/blocks';
import metadata from './block.json';
import { Edit, save } from './edit';

registerBlockType( metadata.name, {
	edit: Edit,
	save,
	transforms: {
		from: [
			{
				type: 'block',
				blocks: [ 'core/paragraph' ],
				isMultiBlock: true,
				transform: ( attributesList ) =>
					createBlock(
						'acme/notice',
						{ message: attributesList.map( ( { content } ) => content ).join( '<br>' ) }
					),
			},
			{
				type: 'prefix',
				prefix: '!!',
				transform: ( content ) => createBlock( 'acme/notice', { message: content } ),
			},
		],
		to: [
			{
				type: 'block',
				blocks: [ 'core/paragraph' ],
				transform: ( { message } ) => createBlock( 'core/paragraph', { content: message } ),
			},
		],
	},
} );
```

## Test

Select a paragraph and open the block switcher in the toolbar: Notice must be listed. Select two paragraphs and switch them: one Notice with both texts must appear. In an empty paragraph type two exclamation marks and a space: the line must become a Notice. Switch the Notice back and check that the text is unchanged. Use undo after each step.

## Applies to

Blocks that stand for a kind of text, list or media. Transforms are read when the block registers, so reload the editor after changing them. A paste handler for files or shortcodes uses the `files` and `shortcode` types in the same list.
