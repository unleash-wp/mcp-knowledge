---
slug: block-theme-template-part-area
title: "Template part area comes from theme.json, not from the file"
type: ai-mistake
status: released
wordpress:
  min: "5.9"
source: "https://developer.wordpress.org/themes/global-settings-and-styles/template-parts/"
summary: "A file in parts/ has no area by itself and is listed as General. Set title and area for each part in theme.json templateParts; only header, footer, uncategorized and, since 7.0, navigation-overlay are accepted."
fix: "Add a templateParts entry with name, title and area to theme.json; use a supported area value."
aliases: ["templateParts", "template part area", "parts header footer", "wp_template_part_area", "sidebar area template part", "template part general", "parts folder", "theme.json templateParts"]
updated: 2026-12-20
---

## Why

An AI creates `parts/header.html` and expects the Site Editor to know it is a header. Core reads the area from `templateParts` in `theme.json` (`_add_block_template_part_area_info()`), matched by the file name without `.html`. Without an entry the part gets the area `uncategorized`, shown as General.

The area must be one that `get_allowed_block_template_part_areas()` returns: `uncategorized`, `header`, `footer` and, since 7.0, `navigation-overlay`. Plugins can add more with the `default_wp_template_part_areas` filter. Another value, for example `sidebar`, is replaced by `uncategorized`, and core triggers a notice about it that is only shown or logged when `WP_DEBUG` is on. The `navigation-overlay` area is described in `navigation-overlay-template-part`.

The key `templateParts` and its sibling `customTemplates` were added to theme.json in 5.9. The examples use schema `"version": 3`, which needs 6.6 or later; on 5.9 to 6.5 write `"version": 2`. Put the part files directly in `parts/`. The handbook does not support subfolders, and core would give a file in a subfolder a slug that contains the folder name.

## Wrong

```json
{
	"version": 3,
	"templateParts": [
		{ "name": "sidebar", "title": "Sidebar", "area": "sidebar" }
	]
}
```

## Right

```json
{
	"version": 3,
	"templateParts": [
		{ "name": "header", "title": "Header", "area": "header" },
		{ "name": "footer", "title": "Footer", "area": "footer" },
		{ "name": "sidebar", "title": "Sidebar", "area": "uncategorized" }
	]
}
```

## Test

Open the list of template parts in the Site Editor: Header and Footer appear under their areas, and the sidebar under General. Turn on `WP_DEBUG`. With the Wrong code, the log has a notice that the area `sidebar` is not supported and the part is listed as General anyway. With the Right code, there is no notice.

## Applies to

Block themes with a theme.json. Child themes inherit the parent's parts.
