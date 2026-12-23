---
slug: theme-json-responsive-and-pseudo-states
title: "theme.json styles for @mobile, @tablet, :hover and the navigation -current state"
type: change
status: released
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/08/05/responsive-block-styles-and-configurable-viewports-in-wordpress-7-1/"
summary: "Since WordPress 7.1 a block in theme.json or in its style attribute can nest @mobile and @tablet styles, pseudo states such as :hover (only Button and Navigation Link) and -current for the current menu item; settings.viewport changes the breakpoints."
fix: "Write the base style first, nest viewport keys outside and pseudo keys inside, set settings.viewport in px, em or rem, and use the block_editor_settings_all flags to hide the editing controls."
aliases: ["@mobile", "@tablet", "settings.viewport", "responsive theme.json", "core/button :hover theme.json", "-current navigation-link", "selectors.states", "responsiveEditingEnabled", "blockStatesEditingEnabled", "block_editor_settings_all", "responsive block styles", "wp_get_global_settings viewport"]
updated: 2026-12-20
---

## Why

Themes used to write media queries in `styles.css` or custom CSS to change a block on small screens. WordPress 7.1 moves this into the style tree. Under a block, or under the `style` attribute of a block instance, the keys `@mobile` and `@tablet` hold the same properties as the base. The base is the desktop style and applies everywhere unless a state overrides it; there is no `@desktop` key. The defaults are `@media (width <= 480px)` for mobile and `480px < width <= 782px` for tablet. A theme changes them with the top-level `settings.viewport`, with `mobile` and `tablet` as numeric `px`, `em` or `rem` lengths; other units or functions are ignored. The setting cannot differ per block.

Pseudo states go inside a viewport key, not the other way round. Which blocks accept them, and the `-current` state, are described in the entry on block pseudo states.

Two editor settings hide the controls and do not remove saved styles: `responsiveEditingEnabled` and `blockStatesEditingEnabled`, both `true` by default. Block-level preset classes now use `:where()` for the block selector, so they have the specificity of a root preset. CSS that relied on the higher specificity of `p.has-accent-color` now ties.

## Right

```json
{
	"version": 3,
	"settings": { "viewport": { "mobile": "30rem", "tablet": "45rem" } },
	"styles": {
		"blocks": {
			"core/button": {
				"color": { "background": "black", "text": "white" },
				":hover": { "color": { "background": "blue" } },
				"@mobile": { ":hover": { "color": { "background": "navy" } } }
			},
			"core/navigation-link": {
				"-current": { "color": { "text": "var:preset|color|contrast" } }
			}
		}
	}
}
```

## Test

Open a page on 7.1 at a width under 30rem and hover the button: the mobile background applies. Add `:hover` under `core/paragraph`: it is dropped. Set `responsiveEditingEnabled` to `false` in `block_editor_settings_all`: the responsive toggle disappears and the saved mobile CSS still loads.

## Applies to

Block themes and plugins using theme.json or Global Styles on WordPress 7.1 and later. On older versions these keys are ignored.
