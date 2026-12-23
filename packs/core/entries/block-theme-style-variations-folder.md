---
slug: block-theme-style-variations-folder
title: "Style variations are theme.json files in the styles folder"
type: guide
status: released
wordpress:
  min: "6.0"
source: "https://developer.wordpress.org/themes/global-settings-and-styles/style-variations/"
summary: "A theme style variation is a partial theme.json file in the styles folder of the theme. It needs no registration. Its title falls back to the file name, and a child theme file with the same file name replaces the parent's."
fix: "Add styles/dark.json with version, title and the settings and styles to change; do not register it in PHP."
aliases: ["style variation", "styles/*.json", "theme variations", "color scheme variation", "register style variation", "wp_theme_json variation", "styles folder", "global styles variation file"]
updated: 2026-12-20
---

## Why

An AI looks for a function or a theme.json key to register a variation. There is none to call: `WP_Theme_JSON_Resolver::get_style_variations()` reads every `.json` file in the `styles` folder of the active theme, also in subfolders, and, for a child theme since 6.2, the folder of the parent. A variation file in the child with the same file name as one in the parent hides the parent's file.

A file holds a `version` (the current schema is `3`, which needs 6.6 or later; before 6.6 use `2`), a `title` and the parts it changes. If `title` is empty, core uses the file name without `.json`. Core sorts the files by path with `ksort()`, so the file names decide the order of the list.

Since 6.6, the `blockTypes` key marks a file as a block style variation instead of a theme variation: files with it are not listed as theme variations. Block style variations are covered in `theme-json-block-style-variation-unregistered`. Once a site owner picks a variation, the choice is stored in the database and wins over file changes; see `theme-user-customizations-override-theme-json`.

## Right

```json
{
	"$schema": "https://schemas.wp.org/trunk/theme.json",
	"version": 3,
	"title": "Dark",
	"settings": {
		"color": {
			"palette": [
				{ "slug": "base", "name": "Base", "color": "#111111" },
				{ "slug": "contrast", "name": "Contrast", "color": "#ffffff" }
			]
		}
	},
	"styles": {
		"color": {
			"background": "var(--wp--preset--color--base)",
			"text": "var(--wp--preset--color--contrast)"
		}
	}
}
```

## Test

Save the file as `styles/dark.json`, open the Site Editor, Styles: "Dark" is listed. Rename the title to an empty string: the list shows `dark`.

## Applies to

Block themes and classic themes with a theme.json.
