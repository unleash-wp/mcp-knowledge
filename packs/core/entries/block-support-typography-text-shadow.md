---
slug: block-support-typography-text-shadow
title: "Text shadow block support: supports.typography.textShadow and presets"
type: change
status: released
topic: create-blocks
wordpress:
  min: "7.2"
source: "https://make.wordpress.org/core/2026/11/11/new-block-support-in-wordpress-7-2-text-shadow/"
summary: "Since WordPress 7.2 a block can opt in to a text shadow control with supports.typography.textShadow; Paragraph and Heading have it, presets come from settings.typography.textShadowPresets and are stored as a slug in the textShadow attribute."
fix: "Declare textShadow in block.json supports, define presets in theme.json, and style with the has-{slug}-text-shadow class or the --wp--preset--text-shadow--{slug} variable."
aliases: ["textShadow block support", "supports typography textShadow", "has-strong-text-shadow", "textShadowPresets", "defaultTextShadowPresets", "text-shadow preset", "var:preset|text-shadow", "text shadow control"]
updated: 2026-12-20
---

## Why

7.1 let `styles.typography.textShadow` hold a raw value in theme.json. In 7.2 text shadow is a block support with presets, like font sizes. A block opts in with `supports.typography.textShadow`; the control is in the Typography panel but hidden until the user turns it on, unless `__experimentalDefaultControls.textShadow` is true. Core ships two presets, Light and Strong. A chosen preset is saved as its slug in the `textShadow` attribute and printed as the class `has-{slug}-text-shadow`, for example `<p class="has-strong-text-shadow">`. Themes add presets in `settings.typography.textShadowPresets` with `name`, `slug` and `textShadow` (for example Soft with `1px 1px 2px rgba(0, 0, 0, 0.3)`); each gives `--wp--preset--text-shadow--{slug}`, and `styles.typography.textShadow` accepts `var:preset|text-shadow|soft`. Global Styles override theme values, and values on a block override both. With seven or more presets the control becomes a dropdown. Set `settings.typography.defaultTextShadowPresets` to `false` to hide the core presets and `textShadow` to `false` to remove the feature. Do not hard-code the shadow value in block CSS when a preset can hold it.

## Right

```json
{
	"supports": {
		"typography": {
			"textShadow": true,
			"__experimentalDefaultControls": { "textShadow": true }
		}
	}
}
```

## Test

On 7.2 select the block: Text shadow is in the Typography panel and lists Light and Strong, and Soft if your theme.json defines it. Pick Strong and check that the saved markup has `has-strong-text-shadow`.

## Applies to

Block plugins and block themes on WordPress 7.2 and later. Older versions ignore the support key.
