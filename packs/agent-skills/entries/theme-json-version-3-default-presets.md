---
slug: theme-json-version-3-default-presets
title: "theme.json version 3 with presets that reuse default slugs"
type: change
status: released
wordpress:
  min: "6.6"
source: "https://make.wordpress.org/core/2024/06/19/theme-json-version-3/"
summary: "In theme.json version 3 the default font size and spacing presets stay active and block theme presets with the same slugs, unless defaultFontSizes or defaultSpacingSizes is set to false."
fix: "Set settings.typography.defaultFontSizes or settings.spacing.defaultSpacingSizes to false when the theme defines its own presets."
aliases: ["theme.json Version 3", "defaultFontSizes", "defaultSpacingSizes", "override font sizes", "Spacing Presets", "theme.json version", "colors", "fonts", "typography", "palette"]
updated: 2026-12-20
---

## Why

Until version 2 a theme preset with the slug of a default one, such as `small`, replaced the default silently. Version 3 treats these presets like every other preset family: the defaults stay on, they claim their slugs, and the theme's own `small` is not used. The theme then shows core sizes where it defined its own. Setting the matching flag to false hands the slugs back to the theme. The default font size slugs are `small`, `medium`, `large` and `x-large`. The default spacing slugs are `20` to `80`. Version 3 is recommended once the minimum supported WordPress version is 6.6.

## Wrong

```json
{
	"version": 3,
	"settings": {
		"typography": {
			"fontSizes": [
				{ "name": "Small", "slug": "small", "size": "0.875rem" }
			]
		}
	}
}
```

## Right

```json
{
	"version": 3,
	"settings": {
		"typography": {
			"defaultFontSizes": false,
			"fontSizes": [
				{ "name": "Small", "slug": "small", "size": "0.875rem" }
			]
		}
	}
}
```

## Test

Open a block with a font size control and confirm that only the theme's sizes appear. Inspect the computed value of `--wp--preset--font-size--small`: it must equal the theme's size.

## Applies to

Block themes that move from version 2 to 3 or define presets with the slugs of the defaults. The same flag exists for the color palette as `defaultPalette`.
