---
slug: theme-json-block-pseudo-states
title: "theme.json pseudo-classes on blocks and block style variations (:hover, :focus)"
type: change
status: released
wordpress:
  min: "7.0"
source: "https://make.wordpress.org/core/2026/03/09/pseudo-element-support-for-blocks-and-their-variations-in-theme-json/"
summary: "Since WordPress 7.0 theme.json accepts :hover, :focus, :focus-visible and :active directly under a block in styles.blocks and under its style variations, not only under styles.elements."
fix: "Put the pseudo-class key inside the block or the variation object; keys other than the four listed are ignored."
aliases: ["theme.json :hover", "button hover theme.json", "pseudo class block", "pseudo selector variation", "core/button :hover", "theme.json :focus-visible", "block style variation hover"]
updated: 2026-12-20
---

## Why

Hover and focus colours could only be set in theme.json for the `button` and `link` elements under `styles.elements`. That left a block such as `core/button`, and any of its style variations like Outline, without a theme.json way to style its states. WordPress 7.0 lets the block object and a variation object hold the keys `:hover`, `:focus`, `:focus-visible` and `:active`, each with the usual style properties inside. Keys other than these four are ignored for `core/button`. States set on the block and on a variation are independent, so both can be defined without a conflict.

In 7.0 this is theme.json only, with no control in Global Styles. WordPress 7.1 adds the same states to the Navigation Link block, lets a state sit inside the responsive keys such as `@mobile`, and stores them in a block's `style` attribute.

## Right

```json
{
	"version": 3,
	"styles": {
		"blocks": {
			"core/button": {
				":hover": {
					"color": { "background": "#1d3557", "text": "#ffffff" }
				},
				"variations": {
					"outline": {
						"color": { "background": "transparent", "text": "currentColor" },
						":hover": {
							"color": { "background": "currentColor", "text": "#ffffff" }
						}
					}
				}
			}
		}
	}
}
```

## Test

Activate a theme with this file on 7.0 and hover a default button and an Outline button on the front end: each takes its own hover colours. Rename `:hover` to `:over` and check that nothing changes.

## Applies to

Block themes on WordPress 7.0 and later, for `core/button` and its variations. Older versions ignore the keys.
