---
slug: post-editor-always-iframed-document-access
title: "Editor scripts that use document or window to reach blocks: the post editor is always iframed in 7.1"
type: ai-mistake
status: released
topic: extend-the-editor
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/08/03/iframed-editor-changes-in-wordpress-7-1/"
summary: "From WordPress 7.1 the post editor canvas is always an iframe, whatever the theme or block API version, so document.querySelector, document-level listeners and window.getComputedStyle in block code look at the admin page, not at the content."
fix: "Take the document from an element in the canvas with ownerDocument and defaultView, and attach listeners with useRefEffect."
aliases: ["iframed editor", "apiVersion 3", "block api version iframe", "ownerDocument defaultView", "useRefEffect", "document.querySelector editor canvas", "editor-canvas iframe", "legacy meta boxes iframe", "editor styles iframe", "enqueue_block_assets"]
updated: 2026-12-20
---

## Why

The site editor and template editor were always iframed. In 7.0 the post editor was iframed only when every block in the post had block API version 3 or higher. WordPress 7.1 removes that condition: the post editor is always iframed, also for classic themes and for sites with legacy meta boxes. The canvas is a separate document with its own `window`. Code that runs in the admin page and calls `document.querySelector( '.wp-block-acme' )`, adds a `document.addEventListener`, measures with `window.getComputedStyle`, or relies on admin CSS to style the canvas, now finds nothing or the wrong thing. Styles for block content must come from the block and editor style fields or `enqueue_block_assets`, which reach the iframe, not from `admin_enqueue_scripts`.

Fix it at the source of the element (the same fix is described in the entry on the iframe editor and global `document`). A block `edit` function can get a ref to its own node, and from there `ref.current.ownerDocument` is the canvas document and `ownerDocument.defaultView` its window. `useRefEffect` from `@wordpress/compose` adds and removes listeners on that node. Keep an eye on libraries that cache `document` at load time.

## Wrong

```js
import { useEffect } from '@wordpress/element';

export function useOutsideClick( onOutside ) {
	useEffect( () => {
		document.addEventListener( 'mousedown', onOutside );
		return () => document.removeEventListener( 'mousedown', onOutside );
	}, [ onOutside ] );
}
```

## Right

```js
import { useRefEffect } from '@wordpress/compose';

export function useOutsideClick( onOutside ) {
	return useRefEffect( ( node ) => {
		const { ownerDocument } = node;
		ownerDocument.addEventListener( 'mousedown', onOutside );
		return () => ownerDocument.removeEventListener( 'mousedown', onOutside );
	}, [ onOutside ] );
}
```

## Test

On 7.1 open a post with the block and click outside it in the canvas. The wrong hook never fires, because the click happens in the iframe document. The right hook fires. Check the page with a theme and a block of API version 2 as well.

## Applies to

Blocks, sidebar plugins and editor scripts on WordPress 7.1 and later. The rule is the same for the site editor on older versions.
