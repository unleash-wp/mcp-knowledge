---
slug: block-style-state-controls-api
title: "Custom block controls for viewport and hover states: getStyleForState and setStyleForState"
type: change
status: released
topic: create-blocks
wordpress:
  min: "7.2"
source: "https://make.wordpress.org/core/2026/11/18/api-for-style-state-aware-block-styling-controls/"
summary: "Since WordPress 7.2 a custom control can read and write the block style for the state picked in the editor with getSelectedBlockStyleState, getStyleForState and setStyleForState, and show itself in a state with the style-state slot."
fix: "Read the selected state, merge your change into getStyleForState() and write it back with setStyleForState() instead of editing attributes.style directly."
aliases: ["getStyleForState", "setStyleForState", "getSelectedBlockStyleState", "hasSelectedBlockStyleState", "style-state slot", "InspectorControls group style-state", "BlockControls style-state", "getViewportMediaQueries", "wp_get_viewport_media_queries", "pseudo state hover block style", "responsive block styles"]
updated: 2026-12-20
---

## Why

The block editor 7.2 has styles per viewport (mobile, tablet) and per pseudo state such as hover. The data lives inside the `style` attribute under the state. A control that writes `attributes.style.dimensions` directly changes the default style even when the user has picked another state. Use `getSelectedBlockStyleState( clientId )` from the `core/block-editor` store, plus `hasSelectedBlockStyleState()` to know whether a non-default state is active. `getStyleForState( style, state )` returns the style object of that state and `setStyleForState( style, state, newStyle )` returns a new `style` object. Both are exported from `@wordpress/block-editor`. Inspector controls are hidden while a state is selected; render yours inside `<InspectorControls group="style-state">`, and toolbar controls for viewport states inside `<BlockControls group="style-state">`. Default toolbar slots are not hidden for pseudo states. For media query strings, `getViewportMediaQueries()` from `@wordpress/global-styles-engine` and `wp_get_viewport_media_queries( $viewports, array( 'include_desktop' => true ) )` in PHP return keys such as `@mobile` and `@tablet`; the defaults are 480px and 782px, and `include_desktop` is false unless set.

## Right

```js
import { getStyleForState, setStyleForState, store } from '@wordpress/block-editor';
import { useSelect } from '@wordpress/data';

const state = useSelect(
	( select ) => select( store ).getSelectedBlockStyleState( clientId ),
	[ clientId ]
);
const current = getStyleForState( attributes.style, state ) || {};

setAttributes( {
	style: setStyleForState( attributes.style, state, {
		...current,
		dimensions: { ...current.dimensions, minHeight: '50vh' },
	} ),
} );
```

## Test

On 7.2 pick the tablet state, change the control, and check that `attributes.style` holds the value under the tablet state while the default style is unchanged.

## Applies to

Custom block controls and plugins that add settings to core blocks on WordPress 7.2 and later.
