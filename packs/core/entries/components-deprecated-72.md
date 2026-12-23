---
slug: components-deprecated-72
title: "Eight @wordpress/components components deprecated in 7.2, and the dead css prop"
type: change
status: released
wordpress:
  min: "7.2"
source: "https://developer.wordpress.org/block-editor/reference-guides/components/"
summary: "Animate, Divider, Elevation, ResponsiveWrapper, Scrollable, Surface, Tip and ZStack log a deprecation warning since 7.2 and are due for removal in 7.4, and the css prop of View is ignored."
fix: "Replace them with plain elements and CSS (design tokens, aspect-ratio), a component from @wordpress/ui such as Notice for Tip, or style and className; do not pass css."
aliases: ["__experimentalDivider", "__experimentalElevation", "__experimentalScrollable", "__experimentalSurface", "__experimentalZStack", "ResponsiveWrapper", "components Tip deprecated", "wp.components.Animate", "View css prop", "emotion css prop removed", "@wordpress/ui Notice"]
signals:
  - match: '\b(?:__experimentalDivider|__experimentalElevation|__experimentalScrollable|__experimentalSurface|__experimentalZStack|ResponsiveWrapper)\b'
    class: context
    language: js
    condition: "the name is imported from @wordpress/components or read from wp.components, not a variable or component of the project with the same name"
updated: 2026-12-20
---

## Why

In the `@wordpress/components` source at the 7.2 state, eight components call `deprecated()` with `since: '7.2'` and `version: '7.4'`: `Animate`, `__experimentalDivider`, `__experimentalElevation`, `ResponsiveWrapper`, `__experimentalScrollable`, `__experimentalSurface`, `Tip` and `__experimentalZStack`. They still render in 7.2, but each use writes a warning to the browser console, and the plan is to remove them in 7.4, after which the import is gone and code that still uses it fails. The messages name the way out for three of them: `ResponsiveWrapper` is replaced by the CSS `aspect-ratio` property, `ZStack` by your own CSS, and `Tip` points to `Notice` from `@wordpress/ui`, and the docs of `Divider` suggest a separator part of the surrounding component or your own CSS with the design tokens. A second change is silent: the `View` component accepts a `css` prop only so that it does not reach the DOM, and ignores it, so code that used the old Emotion `css` prop to style `View` loses its styles without a warning. Use `style` or `className`. A third change since 7.2: the `asButtons` prop of `CircularOptionPicker` is deprecated, use `presentation="toggle-buttons"` (the same prop was added to `ColorPalette`, `GradientPicker` and `DuotonePicker`).

## Wrong

```js
import { __experimentalDivider as Divider, Tip, __experimentalView as View } from '@wordpress/components';
import { createElement } from '@wordpress/element';

export function Help() {
	return createElement(
		View,
		{ css: { padding: 8 } },
		createElement( Tip, null, 'Pick a color first.' ),
		createElement( Divider )
	);
}
```

## Right

```js
import { createElement } from '@wordpress/element';

export function Help() {
	return createElement(
		'div',
		{ className: 'acme-help' },
		createElement( 'p', null, 'Pick a color first.' ),
		createElement( 'hr', { className: 'acme-help__separator' } )
	);
}
```

## Test

Run the editor on 7.2 with the browser console open. The wrong version logs one warning per deprecated component, and the padding from `css` is missing. The right version logs nothing and the class from your stylesheet applies.

## Applies to

Block, plugin and editor screens that import from `@wordpress/components`, from WordPress 7.2 on. Other components keep working; only these eight, the `css` prop of `View` and the `asButtons` prop of `CircularOptionPicker` changed in this release.
