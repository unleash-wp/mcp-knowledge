---
slug: block-dynamic-inner-blocks-save
title: "Dynamic block with inner blocks that saves null"
type: guide
status: released
wordpress:
  min: "5.0"
source: "https://developer.wordpress.org/block-editor/how-to-guides/block-tutorial/creating-dynamic-blocks/"
summary: "A dynamic block that contains inner blocks must still save InnerBlocks.Content, and its render code must output the inner content, or the nested blocks are lost."
fix: "Return InnerBlocks.Content from save() and print $content in the render output."
aliases: ["dynamic InnerBlocks", "InnerBlocks.Content", "save null", "inner blocks disappear", "render_callback content", "nested blocks"]
updated: 2026-12-20
---

## Why

Inner blocks are stored as part of the saved markup of their parent. When `save()` returns `null` for a dynamic block, nothing of the nested blocks is written, so they disappear after the next save. The server then renders the parent with an empty `$content`. The documentation says dynamic blocks with `InnerBlocks` must save the content, and the render code must print `$content` where the nested blocks go. A block can only hold one `InnerBlocks` component.

## Wrong

```js
registerBlockType( 'acme/panel', {
	edit: () => (
		<div { ...useBlockProps() }>
			<InnerBlocks />
		</div>
	),
	save: () => null,
} );
```

## Right

```js
registerBlockType( 'acme/panel', {
	edit: () => (
		<div { ...useBlockProps() }>
			<InnerBlocks />
		</div>
	),
	save: () => <InnerBlocks.Content />,
} );
```

## Test

Add a paragraph inside the block, save and reload: the paragraph must still be there. On the front end the render output must show it. In render.php echo `$content` inside the wrapper.

## Applies to

Server rendered blocks with nested blocks. The render file receives the inner content in `$content`.
