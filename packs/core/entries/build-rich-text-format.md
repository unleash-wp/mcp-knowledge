---
slug: build-rich-text-format
title: "How to add a rich text format with a toolbar button"
type: guide
status: released
wordpress:
  min: "6.6"
source: "https://developer.wordpress.org/block-editor/how-to-guides/format-api/"
summary: "Register an inline format with registerFormatType(), whose edit component renders a RichTextToolbarButton that calls onChange( toggleFormat( value, { type } ) )."
fix: "Call registerFormatType( 'acme/accent', { title, tagName, className, edit } ) in an editor script and toggle the format with toggleFormat() from @wordpress/rich-text."
aliases: ["registerFormatType", "RichTextToolbarButton", "toggleFormat", "format api", "inline format"]
updated: 2026-12-20
---

## Why

A format wraps a selection inside a rich text field in an inline element, like bold does with `strong`. Pick a title that core does not use: its menu already has Highlight. Register it once with a name of the form `namespace/name`, a `title`, the `tagName` it produces and a `className`. A bare element takes `className: null`, but then no other format may own that tag, so give your format its own class on a neutral tag such as `span`. A wrong value is not thrown: the error only appears in the browser console and the format is missing. The `edit` component receives `value`, `onChange` and `isActive`. Render a `RichTextToolbarButton` with an `icon`, a `title` for the tooltip and the accessible name, `isActive` for the pressed state, and call `onChange( toggleFormat( value, { type: name } ) )` on click. The button goes into the dropdown of the toolbar; use `BlockControls` with a `ToolbarButton` for a place in the toolbar itself. The format works in every RichText field, except where `allowedFormats` leaves it out. Read the selection with `getActiveFormat()` and store extra data such as a color in the `attributes` of `applyFormat()`. The class must be styled on the front end too, with a stylesheet on `enqueue_block_assets`, which loads in the editor canvas and on the front end.

## Right

```js
import { registerFormatType, toggleFormat } from '@wordpress/rich-text';
import { RichTextToolbarButton } from '@wordpress/block-editor';
import { __ } from '@wordpress/i18n';

const name = 'acme/accent';

registerFormatType( name, {
	title: __( 'Accent', 'acme' ),
	tagName: 'span',
	className: 'acme-accent',
	edit: ( { value, onChange, isActive } ) => (
		<RichTextToolbarButton
			icon="admin-appearance"
			title={ __( 'Accent', 'acme' ) }
			isActive={ isActive }
			onClick={ () => onChange( toggleFormat( value, { type: name } ) ) }
		/>
	),
} );
```

## Test

Load the script in the editor with the console open: no format error may appear. Select a word in a paragraph and open the More dropdown: Accent must be listed and show a pressed state when the selection already has it. Click it and check the code editor for `span class="acme-accent"`. Click again: the span must disappear. Save, reload and check the front end for the same class and its style.

## Applies to

Editor scripts for plugins that extend text editing. Enqueue the script on `enqueue_block_editor_assets` with the dependencies from the build's asset file. Blocks that do not use RichText do not show the button.
