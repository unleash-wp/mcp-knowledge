---
slug: block-editor-72-small-changes
title: "Block editor 7.2 small changes: Additional CSS on parent-rendered blocks, Paragraph key events, registry.subscribe"
type: change
status: released
wordpress:
  min: "7.2"
source: "https://make.wordpress.org/core/2026/11/18/miscellaneous-editor-changes-in-wordpress-7-2/"
summary: "In 7.2 Additional CSS also applies to blocks a parent renders itself, Paragraph key and input events fire on the canvas, registry.subscribe with an unregistered store listens only to that store, and the image editor stylesheet moved."
fix: "Check rules of Additional CSS that were ignored before, read the target from the synthetic event, import the image editor stylesheet from block-editor."
aliases: ["Additional CSS navigation link", "editableRoot", "editor.BlockListBlock onKeyDown", "wrapperProps onKeyDown paragraph", "registry.subscribe pending listener", "__experimentalImageEditor stylesheet", "mobile multi selection paragraph"]
updated: 2026-12-20
---

## Why

Four small changes. Additional CSS from a block's Advanced panel is now generated when each block renders, so it works for blocks a parent loads itself, such as a Navigation Link inside a Navigation block, which were skipped before; no code change is needed, but rules that were silently ignored now apply, and blocks that already worked get no duplicate. The Paragraph block opts in to moving its `contenteditable` wrapper to the canvas for native multi-selection, so editing events (key, input, composition) fire on the canvas element, not on the block. A filter on `editor.BlockListBlock` that adds `onKeyDown` through `wrapperProps` is still called with a synthetic event whose target is the block, but the native target is the canvas. Heading and List Item will follow; third-party blocks only if they opt in. `registry.subscribe( listener, storeName )` for a store that is not registered yet used to listen to every store; it now waits and listens to that store only, so code that relied on extra calls sees fewer. The stylesheet of the deprecated `__experimentalImageEditor` moved from `@wordpress/block-library` to `@wordpress/block-editor`; change imports of it.

## Right

```js
// Read the target from the synthetic event, and do not depend on the native one.
wrapperProps={ {
	...props.wrapperProps,
	onKeyDown: ( event ) => track( event.key, event.target ),
} }
```

## Test

On 7.2 add a Navigation block with a link and put Additional CSS on the link; the front end shows the rule. Press a key in a Paragraph and check that the handler runs once.

## Applies to

Block, theme and editor plugin code on WordPress 7.2 and later.
