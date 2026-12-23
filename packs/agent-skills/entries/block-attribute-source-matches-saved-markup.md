---
slug: block-attribute-source-matches-saved-markup
title: "Block attribute source that does not match the saved markup"
type: guide
status: released
wordpress:
  min: "5.0"
source: "https://developer.wordpress.org/block-editor/reference-guides/block-api/block-attributes/"
summary: "An attribute with a source is read back from the saved HTML by its selector, so save() must output matching markup, or the value is lost on reload."
fix: "Make the selector match what save() writes, or drop the source so the value lives in the comment delimiter."
aliases: ["attribute not saving", "source html selector", "attributes source", "comment delimiter"]
updated: 2026-12-20
---

## Why

Attributes without a `source` are stored as JSON in the block comment delimiter and need nothing from `save()`. Attributes with a `source` such as `html`, `text`, `attribute` or `query` are extracted from the saved HTML with a selector. Saving them is not automatic: `save()` has to output the element the selector looks for. If the selector and the markup drift apart, the editor finds no value, the regenerated markup no longer matches the saved markup, and the block is flagged as invalid. Brittle selectors also break when the markup changes slightly.

## Wrong

```js
registerBlockType( 'acme/card', {
	attributes: {
		title: { type: 'string', source: 'html', selector: 'h2' },
	},
	save: ( { attributes } ) => (
		<div { ...useBlockProps.save() }>
			<RichText.Content tagName="h3" value={ attributes.title } />
		</div>
	),
} );
```

## Right

```js
registerBlockType( 'acme/card', {
	attributes: {
		title: { type: 'string', source: 'html', selector: 'h3' },
	},
	save: ( { attributes } ) => (
		<div { ...useBlockProps.save() }>
			<RichText.Content tagName="h3" value={ attributes.title } />
		</div>
	),
} );
```

## Test

Type a value, save, reload the editor and check that the field is still filled and the block is valid. Open the code editor and compare the saved markup with the selector.

## Applies to

Static blocks that read attributes from content. Changing a selector later is a markup change and needs a deprecation.
