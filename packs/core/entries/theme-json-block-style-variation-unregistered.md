---
slug: theme-json-block-style-variation-unregistered
title: "theme.json styles for a block style variation that is not registered"
type: ai-mistake
status: released
wordpress:
  min: "6.6"
source: "https://make.wordpress.org/core/2024/06/24/section-styles/"
summary: "Styles for a block style variation in theme.json are dropped unless the variation is registered; a file in the theme's styles folder with title, blockTypes and styles registers it."
fix: "Register the variation with register_block_style() or a styles/ file that has title, blockTypes and styles."
aliases: ["block style variation", "styles/*.json", "blockTypes", "is-style", "section styles", "variations theme.json"]
updated: 2026-12-20
---

## Why

A block style variation is a name that a block offers, such as `outline` for the Button block. In `theme.json`, `styles.blocks.{block}.variations.{slug}` only sets styles for a variation that already exists. A variation that comes from neither `block.json` nor `register_block_style()` is not registered, and WordPress strips its styles without a message. Since WordPress 6.6 a theme can define a variation in a file in its `styles` folder. The file needs `blockTypes` and `styles`, plus a `title`. The `slug` is optional: without it WordPress makes the name from the title in kebab case. A file without `styles` or `blockTypes` is skipped. One file can serve several block types.

## Wrong

```json
{
	"version": 3,
	"styles": {
		"blocks": {
			"core/quote": {
				"variations": {
					"fancy": {
						"color": { "background": "#f4efe6" }
					}
				}
			}
		}
	}
}
```

## Right

```json
{
	"$schema": "https://schemas.wp.org/trunk/theme.json",
	"version": 3,
	"title": "Fancy",
	"slug": "fancy",
	"blockTypes": [ "core/quote" ],
	"styles": {
		"color": { "background": "#f4efe6" }
	}
}
```

## Test

Save the second file as `styles/fancy.json` in the theme. Add a Quote block, pick the Fancy style in the block sidebar and check the background in the editor and on the front end. The block gets the class `is-style-fancy`.

## Applies to

Block themes in WordPress 6.6 or later. A variation registered by a plugin or by `register_block_style()` can still be styled from the `variations` key of `theme.json`.
