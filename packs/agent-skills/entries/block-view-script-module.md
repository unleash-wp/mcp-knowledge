---
slug: block-view-script-module
title: "Interactivity API view script declared as viewScript"
type: guide
status: released
wordpress:
  min: "6.5"
source: "https://developer.wordpress.org/block-editor/reference-guides/block-api/block-metadata/"
summary: "Front end code that imports script modules, such as the Interactivity API, belongs in viewScriptModule; viewScript is for classic WordPress scripts."
fix: "Use viewScriptModule in block.json for view code that uses ES modules or the Interactivity API."
aliases: ["viewScriptModule", "viewScript", "Script Module", "ES Module Block", "Interactivity view.js", "Frontend Script Block", "interactive block", "without jquery", "block frontend javascript", "interactive behavior"]
updated: 2026-12-20
---

## Why

Script modules and classic WordPress scripts are separate systems and are not compatible with each other. The Interactivity API ships as a script module. A file listed under `viewScript` is built as a classic script, where `@wordpress/interactivity` turns into a `wp.interactivity` global and a `wp-interactivity` script dependency. Core registers no such classic script, so the interactive block does not start on the front end. `viewScriptModule` exists since WordPress 6.5 and loads the file as a module, only when the block is on the page. A script that depends on WordPress scripts such as `jquery` stays under `viewScript`.

## Wrong

```json
{
	"apiVersion": 3,
	"name": "acme/counter",
	"viewScript": "file:./view.js"
}
```

## Right

```json
{
	"apiVersion": 3,
	"name": "acme/counter",
	"viewScriptModule": "file:./view.js"
}
```

## Test

Open a page that holds the block and use the block: it must react, and the console must stay free of errors. In the network panel the view file must be requested only on pages that contain the block.

## Applies to

Blocks that run code on the front end and target WordPress 6.5 or later. Older versions need a classic script for the same job.
