---
slug: build-block-richtext-field
title: "How to use the RichText component for editable text"
type: guide
status: released
wordpress:
  min: "6.6"
source: "https://developer.wordpress.org/block-editor/reference-guides/richtext/"
summary: "Bind RichText to a string attribute with source html and a selector, set tagName, identifier, placeholder and allowedFormats, and print the same tag with RichText.Content in save()."
fix: "Use RichText with value and onChange for each editable text, one attribute for each field, and RichText.Content with the same tagName in save."
aliases: ["RichText", "RichText.Content", "allowedFormats", "editable text in block", "contenteditable block"]
updated: 2026-12-20
---

## Why

`RichText` renders an editable element in the canvas with the formatting toolbar, shortcuts, placeholder and paste handling. Do not use a plain `input` or `textarea` for text that people format. The value is an HTML string, stored in a block attribute of type `string` with `source: "html"` and a `selector` that finds the element in the saved markup. Give each field its own selector, such as `h3` and `p`, or the editor reads them back wrongly. `tagName` is the element that is printed, so styles from the front end also apply in the editor. Pass `identifier` with the attribute name so the editor can place the cursor in the right field. `allowedFormats` limits the toolbar to the listed formats, for example `core/bold`, `core/italic` and `core/link`; `withoutInteractiveFormatting` removes links and similar controls when the text sits inside a link or button. `disableLineBreaks` makes Enter do nothing, which suits titles. Do not use the `multiline` prop: it is deprecated since 6.1, so use nested blocks. `save()` must print the value with `RichText.Content` and the same `tagName`, otherwise the markup does not match and the block shows a recovery message. For dynamic blocks the value comes in `$attributes` and is printed with `wp_kses_post()`.

## Right

```js
// block.json attributes:
// { "title": { "type": "string", "source": "html", "selector": "h3" },
//   "text": { "type": "string", "source": "html", "selector": "p" } }
import { RichText, useBlockProps } from '@wordpress/block-editor';
import { __ } from '@wordpress/i18n';

export function Edit( { attributes, setAttributes } ) {
	return (
		<div { ...useBlockProps() }>
			<RichText
				tagName="h3"
				identifier="title"
				value={ attributes.title }
				onChange={ ( title ) => setAttributes( { title } ) }
				placeholder={ __( 'Title', 'acme' ) }
				allowedFormats={ [ 'core/bold', 'core/italic' ] }
				disableLineBreaks
			/>
			<RichText
				tagName="p"
				identifier="text"
				value={ attributes.text }
				onChange={ ( text ) => setAttributes( { text } ) }
				placeholder={ __( 'Write the text', 'acme' ) }
			/>
		</div>
	);
}

export function save( { attributes } ) {
	return (
		<div { ...useBlockProps.save() }>
			<RichText.Content tagName="h3" value={ attributes.title } />
			<RichText.Content tagName="p" value={ attributes.text } />
		</div>
	);
}
```

## Test

Type into both fields, select a word and check that the toolbar offers only bold and italic in the title and all formats in the text. Press Enter in the title: no new line may appear. Save, reload and view the front end: both texts must come back with their formatting and the editor must show no recovery message. Paste text from a website and check that stray markup is cleaned.

## Applies to

Blocks with editable text that is stored in the post. Plain values such as a URL or a number belong in a sidebar control, not in RichText. A format that you write yourself uses the rich text format API.
