---
slug: theme-json-background-gradient-min-width-text-shadow
title: "background.gradient, dimensions.minWidth and typography.textShadow in block.json and theme.json"
type: change
status: released
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/07/26/new-block-support-in-wordpress-7-1-background-gradient-background-gradient/"
summary: "Since WordPress 7.1 a block can opt in to background.gradient (drawn with background-image, so it layers over an image) and dimensions.minWidth, and theme.json accepts styles.typography.textShadow."
fix: "Add gradient or minWidth under supports in block.json, set the matching theme.json keys, and keep color.gradient for blocks that do not opt in."
aliases: ["supports.background.gradient", "style.background.gradient", "dimensions minWidth", "min-width block support", "textShadow theme.json", "text-shadow global styles", "gradient over background image", "safecss_filter_attr gradient url", "dimensionSizes min-width"]
updated: 2026-12-20
---

## Why

`color.gradient` is written with the CSS `background` shorthand, which resets `background-image`, so a block could not show a gradient and an image together. WordPress 7.1 adds `background.gradient`. It is stored at `style.background.gradient`, rendered as a `background-image` list, and the gradient sits over the image. `safecss_filter_attr()` now lets a gradient and a `url()` share one `background-image` value. A block opts in with `supports.background.gradient`; when it does, the gradient tab of the Color panel is hidden. Core enables it for Group, Accordion, Pullquote, Post Content and Quote. Blocks that keep `color.gradient` do not change.

`supports.dimensions.minWidth` works like `minHeight` and writes `min-width`. It is hidden in the inspector unless `__experimentalDefaultControls` lists it, and shown in Global Styles. A theme can switch it on with `settings.dimensions.minWidth` and set `styles.dimensions.minWidth`; a `dimensionSizes` preset is offered when the theme has one.

`styles.typography.textShadow` takes any CSS `text-shadow` value, also in block and element styles, for example link `:hover`. In 7.1 there is no control and no preset. Presets and the block support came in 7.2. The matching theme.json style keys are `styles.background.gradient`, `styles.dimensions.minWidth` and `styles.typography.textShadow`.

## Right

```json
{
	"supports": {
		"background": {
			"backgroundImage": true,
			"gradient": true,
			"__experimentalDefaultControls": { "backgroundImage": true, "gradient": true }
		},
		"dimensions": { "minWidth": true }
	}
}
```

## Test

Set a gradient and an image on a Group block on 7.1: the saved markup holds one `background-image` with both values. On 7.0 the same attribute does nothing. Set `settings.dimensions.minWidth` to `true`: the Dimensions panel offers Minimum width.

## Applies to

Block authors and themes on WordPress 7.1 and later. Text shadow presets need 7.2.
