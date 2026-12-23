---
slug: block-dimensions-width-height-presets
title: "Width and height as block supports, and dimensionSizes presets in theme.json"
type: change
status: released
topic: create-blocks
wordpress:
  min: "7.0"
source: "https://make.wordpress.org/core/2026/03/15/dimensions-support-enhancements-in-wordpress-7-0/"
summary: "WordPress 7.0 adds supports.dimensions.width and supports.dimensions.height, theme.json settings and styles for both, and named size presets under settings.dimensions.dimensionSizes."
fix: "Opt in with dimensions.width or dimensions.height set to true in block.json instead of building your own width attribute; define presets in settings.dimensions.dimensionSizes."
aliases: ["dimensions width", "dimensions height", "dimensionSizes", "--wp--preset--dimension", "block width support", "block height support", "dimension presets", "supports dimensions"]
updated: 2026-12-20
---

## Why

Blocks used to add their own `width` or `height` attribute and their own control, so themes could not set a value in theme.json. WordPress 7.0 makes both standard supports under `dimensions`. Once a block sets `"width": true` or `"height": true`, the inspector and the Styles panel show the control, and a theme can set a default in `styles.blocks.{name}.dimensions`. A value set in the editor overrides the theme value. Both supports honour `__experimentalSkipSerialization` and `__experimentalDefaultControls`.

Presets are a list of `name`, `slug` and `size` under `settings.dimensions.dimensionSizes`; `size` is any CSS length. Each one becomes a custom property named `--wp--preset--dimension--{slug}`. With fewer than eight presets the control is a slider, with eight or more a select list, and a free value can still be typed. A theme hides a control for all blocks with `settings.dimensions.width` or `height` set to false. Nothing breaks for blocks that keep their own attribute; moving to the support is optional.

## Right

```json
{
	"supports": {
		"dimensions": {
			"width": true,
			"height": true
		}
	}
}
```

## Test

Add the block on 7.0: the Dimensions panel shows Width and Height, and a preset from `dimensionSizes` is offered in the control. Set `settings.dimensions.width` to false in theme.json and check that the width control disappears.

## Applies to

Block authors and theme authors on WordPress 7.0 and later.
