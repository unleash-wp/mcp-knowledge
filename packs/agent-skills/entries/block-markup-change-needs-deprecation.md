---
slug: block-markup-change-needs-deprecation
title: "Saved block markup changed without a deprecation"
type: guide
status: released
wordpress:
  min: "5.0"
source: "https://developer.wordpress.org/block-editor/reference-guides/block-api/block-deprecation/"
summary: "Changing the markup or attributes a static block saves marks every existing instance as invalid unless the old version is kept in the deprecated list."
fix: "Keep the previous save, attributes and supports in a deprecated entry and add migrate if attributes changed."
aliases: ["Invalid block", "block validation", "deprecated", "rename block", "unexpected or invalid content"]
updated: 2026-12-20
---

## Why

Existing posts keep the markup that an older version of `save()` produced. When the editor loads them it runs the current `save()` and compares the result. If the two differ, the block shows the message about unexpected or invalid content and the author has to recover it by hand. Renaming the block name has the same effect, because the old name is no longer registered. A `deprecated` entry tells the editor how to read the old markup and rewrite it with the new `save()`.

## Wrong

```js
registerBlockType( 'acme/notice', {
	// ...
	save: ( { attributes } ) => (
		// Was a paragraph in the previous release.
		<RichText.Content tagName="div" { ...useBlockProps.save() } value={ attributes.text } />
	),
} );
```

## Right

```js
const v1 = {
	attributes: { text: { type: 'string', source: 'html', selector: 'p' } },
	save: ( { attributes } ) => (
		<RichText.Content tagName="p" { ...useBlockProps.save() } value={ attributes.text } />
	),
};

registerBlockType( 'acme/notice', {
	// ...
	save: ( { attributes } ) => (
		<RichText.Content tagName="div" { ...useBlockProps.save() } value={ attributes.text } />
	),
	deprecated: [ v1 ],
} );
```

## Test

Keep a post fixture for every released version of the block. Open each in the editor and confirm that no invalid-content message appears and that saving rewrites the markup.

## Applies to

Static blocks whose saved HTML or attribute storage changes. Fully dynamic blocks with `save` returning `null` do not need it.
