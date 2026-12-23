---
slug: build-block-supports
title: "How to add color, spacing and typography with block supports"
type: guide
status: released
wordpress:
  min: "6.3"
source: "https://developer.wordpress.org/block-editor/reference-guides/block-api/block-supports/"
summary: "Switch on color, spacing and typography in the supports field of block.json; WordPress adds the controls, the attributes and the output, and the wrapper must use useBlockProps() or get_block_wrapper_attributes()."
fix: "List the features under supports in block.json and apply the block wrapper props, instead of building your own color pickers and spacing inputs."
aliases: ["block supports", "supports color", "supports spacing", "supports typography", "block.json supports"]
updated: 2026-12-20
---

## Why

A support is a feature that WordPress already knows how to build: the sidebar control, the stored attribute, the CSS class or inline style, and the output on the front end. Declaring it in block.json is shorter and works better than your own control, because values follow the theme's palette and sizes, and Global Styles can set them for all blocks of the type. The `color` support has `text` and `background` on by default, and `gradients`, `link`, `heading` and `button` off. `spacing` takes `padding`, `margin` and `blockGap`, where `blockGap` only works for blocks that also declare `layout`. `typography` takes `fontSize`, `lineHeight` and more, all off until you set them. The values are saved in the `style` attribute and in preset class names, which WordPress adds to the attributes of the wrapper. That is why the root element needs `useBlockProps()` in the editor, `useBlockProps.save()` in a saved block, and `get_block_wrapper_attributes()` in `render.php`. The default theme.json has `margin`, `padding`, `lineHeight` and link colors switched off, so the controls only appear when the theme turns them on under `settings`. Set `html` to `false` for blocks that must not be edited as HTML. Avoid features that start with `__experimental`.

## Right

```json
{
	"$schema": "https://schemas.wp.org/trunk/block.json",
	"apiVersion": 3,
	"name": "acme/panel",
	"title": "Panel",
	"category": "design",
	"textdomain": "acme",
	"supports": {
		"html": false,
		"align": [ "wide", "full" ],
		"color": { "background": true, "text": true, "gradients": true },
		"spacing": { "padding": true, "margin": true },
		"typography": { "fontSize": true, "lineHeight": true }
	},
	"editorScript": "file:./index.js"
}
```

## Test

Select the block with a theme that enables the features and check that the sidebar offers color, spacing and typography. Set a background color and a padding, then open the code editor: the block comment must hold a `style` or preset attribute. View the front end: the wrapper must carry the classes or inline styles. Remove `useBlockProps()` once and confirm that the changes then have no effect. Check with a theme that leaves padding off: the control must be missing there.

## Applies to

Every block whose wrapper can take these styles. Each key under `supports` has its own handbook entry. Newer keys such as `typography.textIndent` (7.0) need a newer WordPress than the rest of this example.
