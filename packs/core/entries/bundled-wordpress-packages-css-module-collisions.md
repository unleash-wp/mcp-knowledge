---
slug: bundled-wordpress-packages-css-module-collisions
title: "Plugins that bundle @wordpress/ui, dataviews or components: update for CSS module class collisions"
type: change
status: released
topic: extend-the-editor
wordpress:
  min: "7.2"
source: "https://make.wordpress.org/core/2026/11/16/update-bundled-wordpress-packages-and-wordpress-build-to-fix-css-module-class-name-collisions/"
summary: "Copies of the same package at different versions shared CSS module class names, so styles leaked between them; 7.2 builds class names from the CSS content, and bundling plugins should update to the fixed package versions."
fix: "Update bundled @wordpress/ui, admin-ui, grid and components to the fixed versions, and @wordpress/build for your own CSS modules; rebuild and release before 7.2."
aliases: ["@wordpress/build css modules", "css module class name collision", "bundled @wordpress/ui", "bundled dataviews", "@wordpress/admin-ui", "@wordpress/grid", "wp-components script", "focus ring on every tab"]
updated: 2026-12-20
---

## Why

Some `@wordpress/*` packages are compiled into each plugin that uses them. A bug in `@wordpress/build` made class names depend only on file path and class name, not on the CSS. When WordPress and a plugin, or two plugins, loaded copies with different styles, each copy's styles hit the other copy's components, with results such as a focus ring on every hovered tab. From 7.2 class names change with the CSS, so copies share them only when the CSS is identical. Packages shipped with 7.2 are built this way, so an older bundled copy no longer collides with them; two older copies from different plugins still can. The fix first appears in `@wordpress/ui` 0.26.0, `@wordpress/admin-ui` 3.1.0, `@wordpress/grid` 0.11.0 and `@wordpress/components` 44.0.0; `@wordpress/dataviews` and `@wordpress/build` also carry it, so take their newest release. A plugin that loads components through the `wp-components` script gets the fixed copy from core.

## Right

```json
{
	"dependencies": {
		"@wordpress/ui": "^0.26.0",
		"@wordpress/admin-ui": "^3.1.0"
	}
}
```

## Test

Rebuild, load the screen next to a plugin that bundles an older copy, and check that tabs and buttons have the styles of their own version.

## Applies to

Plugins that bundle these packages from npm, on WordPress 7.2 and later.
