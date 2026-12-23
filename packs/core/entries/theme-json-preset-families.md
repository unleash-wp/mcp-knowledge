---
slug: theme-json-preset-families
title: "theme.json presets for aspect ratios, border radius and text shadow"
type: guide
status: released
wordpress:
  min: "6.9"
source: "https://developer.wordpress.org/themes/global-settings-and-styles/settings/"
summary: "Besides colors and font sizes, theme.json defines presets for aspect ratios (6.6), border radius sizes (6.9) and text shadows (7.2); each produces a --wp--preset custom property, so styles refer to the variable, not a repeated value."
fix: "Declare the values under settings.dimensions.aspectRatios, settings.border.radiusSizes or settings.typography.textShadowPresets with a slug, and use var(--wp--preset--...) in CSS and styles."
aliases: ["aspectRatios", "radiusSizes", "textShadowPresets", "defaultAspectRatios", "defaultTextShadowPresets", "--wp--preset--aspect-ratio", "--wp--preset--border-radius", "--wp--preset--text-shadow", "has-text-shadow", "theme.json presets"]
updated: 2026-12-20
---

## Why

A preset in `theme.json` is a named value with a slug. WordPress turns each preset into a CSS custom property on the page and the editor, so the same value is used in blocks, patterns and custom CSS, and an owner changes it in one place. The list of preset families in the 7.2 source includes three newer ones. `settings.dimensions.aspectRatios` (6.6) gives `--wp--preset--aspect-ratio--{slug}`, with a `ratio` per entry, and `defaultAspectRatios` switches the core list off. `settings.border.radiusSizes` (6.9) gives `--wp--preset--border-radius--{slug}`, with a `size` per entry. `settings.typography.textShadowPresets` (7.2) gives `--wp--preset--text-shadow--{slug}` and the class `.has-{slug}-text-shadow`, with a `textShadow` value; `defaultTextShadowPresets` switches off core's own. Each entry needs `name`, `slug` and its value key. Slugs are written in kebab-case, since they end up in a custom property name. Using the variable in `styles` or in the stylesheet, for example `var(--wp--preset--border-radius--small)`, keeps the theme consistent; a hard-coded `6px` copied into ten rules defeats the point. A theme that supports an older WordPress than the family needs must not rely on its variable: it is not defined there.

## Right

```json
{
	"$schema": "https://schemas.wp.org/trunk/theme.json",
	"version": 3,
	"settings": {
		"border": {
			"radiusSizes": [
				{ "name": "Small", "slug": "small", "size": "0.25rem" },
				{ "name": "Large", "slug": "large", "size": "1rem" }
			]
		},
		"dimensions": {
			"aspectRatios": [
				{ "name": "Wide card", "slug": "wide-card", "ratio": "16/9" }
			]
		}
	},
	"styles": {
		"blocks": {
			"core/image": {
				"border": { "radius": "var(--wp--preset--border-radius--small)" }
			}
		}
	}
}
```

## Test

Load the site on WordPress 6.9 or later (text shadows need 7.2) and inspect `:root` in the browser: `--wp--preset--border-radius--small` and `--wp--preset--aspect-ratio--wide-card` are defined, and an image block uses the small radius.

## Applies to

Block themes and child themes using theme.json version 3, on WordPress 6.6 for aspect ratios, 6.9 for radius sizes and 7.2 for text shadows.
