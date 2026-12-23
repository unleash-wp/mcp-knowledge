---
slug: interactivity-html-directive
title: "Render HTML from the Interactivity store with data-wp-html and asDangerousHTML"
type: change
status: released
wordpress:
  min: "7.2"
source: "https://make.wordpress.org/core/2026/11/17/changes-to-the-interactivity-api-in-wordpress-7-2/"
summary: "Since WordPress 7.2 data-wp-html sets the inner HTML of an element, but only from a value made by asDangerousHTML() in JavaScript or wp_interactivity_as_dangerous_html() in PHP; a plain string empties the element."
fix: "Wrap trusted HTML with asDangerousHTML() or wp_interactivity_as_dangerous_html() and bind it with data-wp-html; do not use data-wp-text or innerHTML in a watch callback for markup."
aliases: ["data-wp-html", "asDangerousHTML", "wp_interactivity_as_dangerous_html", "interactivity innerHTML", "render html in interactivity", "dangerouslySetInnerHTML interactivity", "wpServerHtml", "WP_Interactivity_Dangerous_HTML"]
updated: 2026-12-20
---

## Why

`data-wp-text` shows markup as text. Setting `innerHTML` in a `data-wp-watch` callback works, but the router can overwrite it on client navigation. WordPress 7.2 adds `data-wp-html` for this. It renders only values that your own code marked as trusted; a plain string, even from state, empties the element and warns in script debug mode. `null`, `undefined` or a missing path also empty it. The marker does not clean anything, so the HTML must come from a source you trust. Never mark a value read from `data-wp-context` or user input. Copying a marked value into context, spreading it into a new object or sending it as JSON drops the mark. The content of the element is inert for the Interactivity API: directives inside it do not run, and regions inside it are not hydrated. It is still live HTML for the browser. The directive cannot share an element with `data-wp-text`, `data-wp-each` or `data-wp-router-region`. On the server, mark the HTML with `wp_interactivity_as_dangerous_html()` inside `wp_interactivity_state()`, after your own escaping; the markup is rendered into the element, and the client receives only `{ "wpServerHtml": true }` and keeps that content until your store sets a new value.

## Right

```js
import { asDangerousHTML, store } from '@wordpress/interactivity';

const { state } = store( 'acme/preview', {
	actions: {
		*load() {
			const response = yield fetch( state.url );
			// The server returns markup that was already escaped and filtered.
			state.preview = asDangerousHTML( yield response.text() );
		},
	},
} );
```

## Test

On 7.2 click the button that runs `load`: the element shows the formatted markup. Assign a plain string to `state.preview` and the element is empty, with a warning when `SCRIPT_DEBUG` is on.

## Applies to

Blocks and plugins with an Interactivity store on WordPress 7.2 and later. Older versions have no `data-wp-html`; the function must be guarded with `function_exists()` if the plugin supports them.
