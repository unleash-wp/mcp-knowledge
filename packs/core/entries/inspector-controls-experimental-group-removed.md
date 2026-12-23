---
slug: inspector-controls-experimental-group-removed
title: "InspectorControls __experimentalGroup is removed: use group"
type: ai-mistake
status: released
topic: create-blocks
wordpress:
  min: "7.2"
source: "https://make.wordpress.org/core/2026/11/18/miscellaneous-editor-changes-in-wordpress-7-2/"
summary: "WordPress 7.2 removes the __experimentalGroup prop of InspectorControls and InspectorControls.Slot; controls that still pass it land in the default group, outside the Advanced or Typography panel."
fix: "Rename the prop to group, which works since 6.2, or use InspectorAdvancedControls for the Advanced panel."
aliases: ["__experimentalGroup", "InspectorControls group", "InspectorAdvancedControls", "inspector advanced panel", "ToolsPanelItem typography panel", "InspectorControls.Slot"]
signals:
  - match: '__experimentalGroup'
    class: context
    language: js
    condition: "the prop is set on InspectorControls or InspectorControls.Slot, not a comment or a different component"
updated: 2026-12-20
---

## Why

`__experimentalGroup` became `group` in WordPress 6.2 and logged a warning that named 6.4 for removal. Models trained on older code still write the old name. In 7.2 it is gone, with no error: the controls render in the default group with the block's other settings. A control meant for Advanced then sits above it, and a `ToolsPanelItem` meant for Typography has no panel around it. The new name works from 6.2, so no version check is needed.

## Wrong

```js
<InspectorControls __experimentalGroup="advanced">
	<TextControl label={ __( 'Custom ID' ) } value={ id } onChange={ setId } />
</InspectorControls>
```

## Right

```js
<InspectorControls group="advanced">
	<TextControl label={ __( 'Custom ID' ) } value={ id } onChange={ setId } />
</InspectorControls>
```

## Test

On 7.2 select the block: the field is inside the Advanced panel. With the old prop it is shown among the main settings.

## Applies to

Block plugins that extend the inspector, on all versions from 6.2; the old name fails from 7.2.
