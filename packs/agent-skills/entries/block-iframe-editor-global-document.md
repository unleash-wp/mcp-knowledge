---
slug: block-iframe-editor-global-document
title: "Editor code that reaches for the global document or window"
type: guide
status: released
wordpress:
  min: "6.3"
source: "https://developer.wordpress.org/block-editor/reference-guides/block-api/block-api-versions/block-migration-for-iframe-editor-compatibility/"
summary: "In the iframe editor the block content lives in its own document and window, so edit code must get them from the block element, not from the globals."
fix: "Take ownerDocument and defaultView from the element, preferably inside useRefEffect."
aliases: ["iframe editor", "document.querySelector Block", "window addEventListener Editor", "useRefEffect", "ownerDocument", "editor scripts"]
updated: 2026-12-20
---

## Why

Since WordPress 7.1 the post editor is always iframed. Editor scripts run in the admin page, but the blocks render in an iframe with its own `document` and `window`. Code that calls `document.querySelector()` or adds a listener to the global `window` finds nothing in the canvas, or listens to the wrong frame. The usual symptom is a control or library that works on the front end and does nothing in the editor. A ref to the block element leads to the right objects through `ownerDocument` and `defaultView`, and `useRefEffect` runs again when the ref changes.

## Wrong

```js
import { useEffect } from '@wordpress/element';
import { useBlockProps } from '@wordpress/block-editor';

export default function Edit() {
	useEffect( () => {
		const onResize = () => {};
		window.addEventListener( 'resize', onResize );
		document.querySelector( '.acme-slider' );
		return () => window.removeEventListener( 'resize', onResize );
	}, [] );
	return <div { ...useBlockProps() }>Slider</div>;
}
```

## Right

```js
import { useRefEffect } from '@wordpress/compose';
import { useBlockProps } from '@wordpress/block-editor';

export default function Edit() {
	const ref = useRefEffect( ( element ) => {
		const { defaultView } = element.ownerDocument;
		const onResize = () => {};
		defaultView.addEventListener( 'resize', onResize );
		return () => defaultView.removeEventListener( 'resize', onResize );
	}, [] );
	return <div { ...useBlockProps( { ref } ) }>Slider</div>;
}
```

## Test

Open a post in the Gutenberg plugin, which always uses the iframe, and check that the behaviour works with the block inserted. Resize the viewport and confirm the handler fires.

## Applies to

Block edit components and any editor script that touches block content. Libraries that use the globals internally need an element argument or a patch.
