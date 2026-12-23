---
slug: block-custom-css-support
title: "Custom CSS per block instance: the customCSS block support and style.css"
type: change
status: released
topic: create-blocks
wordpress:
  min: "7.0"
source: "https://make.wordpress.org/core/2026/03/15/custom-css-for-individual-block-instances-in-wordpress-7-0/"
summary: "Since WordPress 7.0 every block has a customCSS support: an editor with the edit_css capability can add CSS to one block instance, stored in the style attribute under css and printed with a generated class."
fix: "Set supports.customCSS to false in block.json for a block that must not get the field; make server-rendered blocks output a normal HTML element as the outermost tag."
aliases: ["customCSS", "supports customCSS", "block custom css", "has-custom-css", "wp-custom-css", "edit_css block", "additional css per block", "style.css attribute"]
updated: 2026-12-20
---

## Why

Before 7.0 a one-off rule for a single block meant a custom class name plus a rule in the global Custom CSS field. WordPress 7.0 adds a `customCSS` block support that is on by default. It shows a Custom CSS box in the Advanced panel of the inspector, and only users with the `edit_css` capability see it. The box takes declarations without a selector, and `&` stands for the block, so `& a { color: red; }` targets links inside it. HTML in the field is rejected.

The CSS is saved in the block's `style` attribute under the key `css`. At render time core adds the class `has-custom-css` and a class made from a hash of the block to the outermost element, and prints the rules in a style element wrapped in `:root :where(...)`. That stylesheet depends on `global-styles`, so it loads after, and can override, theme and Global Styles rules. For a block with a `render_callback` or a `render` file core finds the first tag with the HTML Tag Processor, so the output must start with a real element and not with plain text.

Core already opts out `core/freeform`, `core/html`, `core/missing`, `core/more`, `core/nextpage`, `core/shortcode` and `core/block`. A custom block that wraps raw output, or breaks when its root element gets a class, should opt out too.

## Right

```json
{
	"apiVersion": 3,
	"name": "acme/embed-box",
	"title": "Embed box",
	"supports": {
		"customCSS": false
	}
}
```

## Test

On 7.0 add a heading, open Advanced and enter `color: blue;`. The saved markup has `"style":{"css":"color: blue;\n"}` and the front end shows the class `has-custom-css`. Log in as a user without `edit_css` and check that the box is gone. For the block with `customCSS` set to false the box must not appear.

## Applies to

Block authors and theme developers on WordPress 7.0 and later. Nothing is needed for blocks that can take the extra class.
