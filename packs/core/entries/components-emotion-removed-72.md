---
slug: components-emotion-removed-72
title: "@wordpress/components 7.2: no Emotion, StyleProvider cache gone, palette presentation prop"
type: change
status: released
wordpress:
  min: "7.2"
source: "https://make.wordpress.org/core/2026/11/10/editor-components-updates-in-wordpress-7-2/"
summary: "In 7.2 @wordpress/components is fully on SCSS Modules: Emotion class merging, the Emotion cache of StyleProvider and the transitive Emotion dependencies are gone, FontFamilyControl has new classes, and ColorPalette gets a presentation prop."
fix: "Merge order-sensitive Emotion styles in one css() call, give iframes your own CacheProvider, list Emotion yourself, and use presentation instead of asButtons."
aliases: ["emotion removed components", "__experimentalStyleProvider", "CacheProvider iframe", "cx css emotion order", "block-editor-font-family-control__label", "ColorPalette presentation", "asButtons deprecated", "GradientPicker presentation", "DuotonePicker", "listbox toggle-buttons command-buttons"]
updated: 2026-12-20
---

## Why

7.2 finishes the move of `@wordpress/components` from Emotion to SCSS Modules. Documented props and `className` keep working, but five things can break code. First, joining class names no longer merges Emotion styles; build overlapping or order-sensitive declarations in one `css()` call and pass the result to `cx()`. Second, `StyleProvider` no longer manages an Emotion cache; for Emotion components rendered in an iframe or portal, create a cache with that document's `head` as container and wrap the content in `CacheProvider`. Third, Components and DataViews no longer bring Emotion in transitively, so a plugin that imports it must list it itself, and the `@emotion/is-prop-valid` filter of Framer Motion is gone, so application-only props may reach DOM elements. Fourth, `__experimentalFontFamilyControl` uses `@wordpress/ui`: keep `.block-editor-font-family-control`, use `__label` and `__hint` for text, the old `components-custom-select-control` and input classes are gone, and popup items render outside the root; style a whole item through `options[].className`. Fifth, `ColorPalette`, `GradientPicker` and `DuotonePicker` accept `presentation`: `listbox` (default, one tab stop), `toggle-buttons` (`aria-pressed`) or `command-buttons`. `asButtons` still works but is deprecated; `presentation` wins when both are set.

## Right

```js
import { css, cx } from '@emotion/css';

const className = cx( css( baseStyles, isOpen && openStyles ), props.className );

<ColorPalette colors={ colors } value={ value } onChange={ setValue } presentation="toggle-buttons" />;
```

## Test

Open an editor with the plugin on 7.2, in the main document and in an iframe. Styles that depend on declaration order match 7.1, and a swatch palette with `presentation="toggle-buttons"` reports `aria-pressed`.

## Applies to

Plugins that import `@wordpress/components`, its Emotion styles or `FontFamilyControl` on WordPress 7.2 and later. The deprecated components are in the entry about deprecated components.
