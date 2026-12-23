---
slug: interactivity-server-state-navigation
title: "Expecting store state to follow the server after client navigation"
type: guide
status: released
wordpress:
  min: "6.9"
source: "https://developer.wordpress.org/block-editor/reference-guides/interactivity-api/api-reference/"
summary: "After actions.navigate() the values from getServerState() and getServerContext() are replaced by the new page, but the client state is only merged, so existing client values stay unless you copy the server values."
fix: "Read getServerState() or getServerContext() in a callback and write the values you want into the client state."
aliases: ["getServerState", "getServerContext", "interactivity-router", "actions.navigate", "client navigation state", "Router Region"]
updated: 2026-12-20
---

## Why

When the router loads another page, WordPress replaces the data that `getServerState()` and `getServerContext()` return with the values of that page. The store's own state and context are merged softly: new properties are added, existing ones keep what the user changed. A value the server changed, such as a cart count, therefore does not appear in `state` after navigation. It is only visible in the server snapshot. A callback that reads the snapshot runs on every navigation, so it is the place to copy the values you want to update. Do not rely on state set on first load to equal the server after the user moved to another page.

## Wrong

```js
import { store } from '@wordpress/interactivity';

const { state } = store( 'acme', {
	callbacks: {
		showCount() {
			return state.cartCount;
		},
	},
} );
```

## Right

```js
import { store, getServerState } from '@wordpress/interactivity';

const { state } = store( 'acme', {
	callbacks: {
		syncCount() {
			state.cartCount = getServerState().cartCount;
		},
	},
} );
```

## Test

Navigate between two pages with the router where the server prints a different `cartCount` through `wp_interactivity_state()`, and check that the displayed count follows the new page. Attach the callback with `data-wp-watch`.

## Applies to

Blocks that use `@wordpress/interactivity-router`. The snapshot objects are deep copies, so changing them does not alter the server data.
