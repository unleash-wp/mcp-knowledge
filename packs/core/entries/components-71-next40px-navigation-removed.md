---
slug: components-71-next40px-navigation-removed
title: "@wordpress/components 7.1: __next40pxDefaultSize ignored, Navigation and __experimentalApplyValueToSides removed"
type: change
status: released
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/07/23/editor-components-updates-in-wordpress-7-1/"
summary: "In WordPress 7.1 form controls are 40px high without any prop, __next40pxDefaultSize and size on a few controls do nothing, the Navigation component and __experimentalApplyValueToSides are gone, and the css prop of View is inert."
fix: "Delete __next40pxDefaultSize, replace Navigation with Navigator, and style View and its siblings with style or className and SCSS or plain CSS."
aliases: ["__next40pxDefaultSize", "__unstable-large", "Navigation component removed", "Navigator", "__experimentalApplyValueToSides", "BoxControl", "ToggleGroupControl size", "emotion css prop View", "cx css fragments", "40px form controls", "wp.components.Navigation"]
updated: 2026-12-20
---

## Why

The prop `__next40pxDefaultSize` let a component opt in to the new 40px height. 7.1 makes 40px the only size. The prop has no effect, and `__next40pxDefaultSize={ false }` no longer keeps the old 36px. It covers form controls such as `TextControl`, `SelectControl`, `InputControl`, `NumberControl`, `ComboboxControl`, `RangeControl`, `SearchControl`, `UnitControl` and `FormTokenField`, and a few controls of `@wordpress/block-editor` (`FontFamilyControl`, `LineHeightControl` and others). `Button` still uses its own prop. On `BorderBoxControl`, `BorderControl`, `FontSizePicker` and `ToggleGroupControl` the `size` prop is deprecated too, and `size="__unstable-large"` added only for height can go.

Two things are removed. The `Navigation` component with its subcomponents, deprecated since 6.8: use `Navigator`. The utility `__experimentalApplyValueToSides`; `BoxControl` itself stays. A script that imports them now gets `undefined` from `wp.components` and fails at render time.

The Emotion to SCSS modules migration starts in 7.1 and is finished in 7.2; the advice on `cx()`, `css()` and the `View` `css` prop is in the entry on 7.2 components.

## Wrong

```js
import { __experimentalApplyValueToSides, Navigation, TextControl } from '@wordpress/components';

<TextControl __next40pxDefaultSize label="Name" value={ name } onChange={ setName } />;
```

## Right

```js
import { TextControl } from '@wordpress/components';

<TextControl label="Name" value={ name } onChange={ setName } />;
```

## Test

Build the plugin and open the screen on 7.1: no console warning about the prop, the field is 40px high. Search the source for `Navigation`, `__experimentalApplyValueToSides` and `css=` on `View`.

## Applies to

Plugins that build editor and admin interfaces with `@wordpress/components` on WordPress 7.1 and later. Eight more components are deprecated in 7.2, see the entry on 7.2 components.
