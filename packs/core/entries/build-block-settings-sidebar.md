---
slug: build-block-settings-sidebar
title: "How to add block settings with InspectorControls"
type: guide
status: released
wordpress:
  min: "6.6"
source: "https://developer.wordpress.org/block-editor/getting-started/fundamentals/block-in-the-editor/"
summary: "Render InspectorControls next to the block markup in edit(), put the controls in a PanelBody, and write each change back with setAttributes() into an attribute that block.json declares."
fix: "Declare the attribute in block.json, then return InspectorControls with a PanelBody and a stable control from @wordpress/components next to the block."
aliases: ["InspectorControls", "block settings sidebar", "PanelBody", "setAttributes", "ToggleControl", "SelectControl", "block options panel"]
updated: 2026-12-20
---

## Why

`InspectorControls` is a slot: whatever you render inside it appears in the sidebar while the block is selected, and nowhere else. Return it as a sibling of the block markup in a fragment. Every control writes its value with `setAttributes()`, so the value must be an attribute in `block.json` with a type, otherwise it is dropped. Use the ready made controls from `@wordpress/components` (`ToggleControl`, `SelectControl`, `TextControl`, `PanelBody`) instead of your own inputs: they bring labels, focus handling and keyboard support. Every control needs a `label`, and `help` text appears below it for a longer explanation. `ToolsPanel` and `ToolsPanelItem` are exported only as `__experimentalToolsPanel`, so there is no stable alternative to `PanelBody` yet. To place controls elsewhere, pass `group="styles"` for the Styles tab or `group="advanced"` for the Advanced panel. Settings that every block can have, such as colors and spacing, belong in `supports` instead of custom controls.

## Right

```js
// block.json attributes:
// { "tone": { "type": "string", "default": "info" }, "dismissible": { "type": "boolean", "default": false } }
import { InspectorControls, useBlockProps } from '@wordpress/block-editor';
import { PanelBody, SelectControl, ToggleControl } from '@wordpress/components';
import { __ } from '@wordpress/i18n';

export default function Edit( { attributes, setAttributes } ) {
	const { tone, dismissible } = attributes;

	return (
		<>
			<InspectorControls>
				<PanelBody title={ __( 'Notice settings', 'acme' ) }>
					<SelectControl
						label={ __( 'Tone', 'acme' ) }
						value={ tone }
						options={ [
							{ label: __( 'Information', 'acme' ), value: 'info' },
							{ label: __( 'Warning', 'acme' ), value: 'warning' },
						] }
						onChange={ ( value ) => setAttributes( { tone: value } ) }
					/>
					<ToggleControl
						label={ __( 'Can be dismissed', 'acme' ) }
						help={ __( 'Shows a close button for visitors.', 'acme' ) }
						checked={ dismissible }
						onChange={ ( value ) => setAttributes( { dismissible: value } ) }
					/>
				</PanelBody>
			</InspectorControls>
			<div { ...useBlockProps( { className: `is-tone-${ tone }` } ) }>{ __( 'Notice', 'acme' ) }</div>
		</>
	);
}
```

## Test

Select the block and open the sidebar: the panel must show both controls with their labels. Change each one and open the code editor: the block comment must contain the new values. Select another block type: the panel must disappear. Tab through the controls with the keyboard and check that each one can be reached and changed.

## Applies to

Blocks with settings that are not text editing. For settings on the text itself use `BlockControls`, the toolbar above the block. Controls outside the sidebar, such as a placeholder with its own form, use the same components.
