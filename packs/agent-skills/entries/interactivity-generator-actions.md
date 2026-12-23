---
slug: interactivity-generator-actions
title: "Async store action written with async and await"
type: guide
status: released
wordpress:
  min: "6.5"
source: "https://developer.wordpress.org/block-editor/reference-guides/interactivity-api/api-reference/"
summary: "Write asynchronous store actions as generator functions with yield, because async functions lose the scope that getContext() and state getters depend on."
fix: "Use function* and yield for each awaited step."
aliases: ["async action", "generator function", "yield Interactivity", "getContext after await", "lost scope", "async await Store"]
updated: 2026-12-20
---

## Why

The store restores a scope, the element and its context, before an action runs. With `async` and `await` the caller cannot tell when the function pauses or resumes, so the scope is not restored. If two elements run the same action and the user clicks the second one while the first is waiting, a `getContext()` call or a getter such as `state.isOpen` read after the `await` can return the context of the wrong element. Reads before the first `await` are safe. A generator hands control back to the store at each `yield`, and the store restores the scope before it continues. The bug shows up as a value from another instance appearing after a delay, and it is hard to reproduce.

## Wrong

```js
import { store, getContext } from '@wordpress/interactivity';

store( 'acme', {
	actions: {
		loadMore: async () => {
			const response = await fetch( getContext().url );
			getContext().items = await response.json();
		},
	},
} );
```

## Right

```js
import { store, getContext } from '@wordpress/interactivity';

store( 'acme', {
	actions: {
		*loadMore() {
			const response = yield fetch( getContext().url );
			getContext().items = yield response.json();
		},
	},
} );
```

## Test

Put the block twice on a page with different context values and click the second instance while the first request is still running. Each instance must end with its own data.

## Applies to

Every action or callback of an Interactivity API store that waits for something. Use `withSyncEvent()` with a generator when the action also needs the event synchronously.
