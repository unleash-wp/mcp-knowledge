---
slug: interactivity-directives-need-server-processing
title: "Interactivity directives that the server does not process"
type: guide
status: released
wordpress:
  min: "6.5"
source: "https://developer.wordpress.org/block-editor/reference-guides/interactivity-api/core-concepts/server-side-rendering/"
summary: "A block's directives are processed on the server only if block.json sets supports.interactivity; outside blocks, pass the HTML through wp_interactivity_process_directives()."
fix: "Add supports.interactivity true to block.json, or call wp_interactivity_process_directives() on the markup."
aliases: ["supports interactivity", "wp_interactivity_process_directives", "Server Directive Processing", "data-wp directives", "Hydration", "Interactivity API Server", "interactive block", "without jquery", "block frontend javascript", "interactive behavior"]
updated: 2026-12-20
---

## Why

The server needs to run the directives to write the first HTML correctly: lists from `data-wp-each`, texts from `data-wp-text`, attributes from `data-wp-bind`. Without that step the page ships the raw template, content is missing or wrong until JavaScript loads, and layout shifts follow. Blocks opt in with `supports.interactivity` in block.json, and WordPress then processes the output of the outermost interactive block. Themes and plugins without block.json call `wp_interactivity_process_directives()` themselves on the finished HTML string, once at the outermost level. The function returns the input unchanged when the HTML has unbalanced tags.

## Wrong

```json
{
	"apiVersion": 3,
	"name": "acme/fruit-list",
	"render": "file:./render.php",
	"viewScriptModule": "file:./view.js"
}
```

## Right

```json
{
	"apiVersion": 3,
	"name": "acme/fruit-list",
	"supports": {
		"interactivity": true
	},
	"render": "file:./render.php",
	"viewScriptModule": "file:./view.js"
}
```

## Test

View the page source with JavaScript disabled: the list items and the attribute values must already be in the HTML. In a classic theme, echo the processed string and make sure that unbalanced tags do not leave the output unprocessed.

## Applies to

Server rendered interactive blocks (WordPress 6.5 and later) and themes or plugins that print directives by hand.
