---
slug: interactivity-sync-event-handlers
title: "Store action that needs the event synchronously without withSyncEvent"
type: change
status: released
wordpress:
  min: "6.8"
source: "https://make.wordpress.org/core/2025/03/24/interactivity-api-best-practices-in-6-8/"
summary: "Actions that call event.preventDefault(), stopPropagation(), stopImmediatePropagation() or read event.currentTarget must be wrapped in withSyncEvent(), because handlers are moving to asynchronous by default."
fix: "Wrap the action in withSyncEvent() from @wordpress/interactivity."
aliases: ["withSyncEvent", "preventDefault Interactivity", "synchronous event", "deprecation warning Interactivity", "data-wp-on", "data-wp-on-async"]
updated: 2026-12-20
---

## Why

To keep interactions fast, the Interactivity API is moving to run handlers asynchronously and to yield between them. Once a handler runs later, calling `event.preventDefault()` no longer stops the browser's default action. WordPress 6.8 prepares for this and logs a deprecation warning when an action uses `event.currentTarget`, `preventDefault()`, `stopPropagation()` or `stopImmediatePropagation()` without `withSyncEvent()`. Today the code still works, but it will break in a later release. Other event properties such as `event.target` do not need the wrapper. The older `data-wp-on-async` directives were an opt-in to this behaviour and are deprecated in favor of the default, as the 7.2 dev note states.

## Wrong

```js
import { store } from '@wordpress/interactivity';

store( 'acme', {
	actions: {
		preventNavigation: ( event ) => {
			event.preventDefault();
		},
	},
} );
```

## Right

```js
import { store, withSyncEvent } from '@wordpress/interactivity';

store( 'acme', {
	actions: {
		preventNavigation: withSyncEvent( ( event ) => {
			event.preventDefault();
		} ),
	},
} );
```

## Test

Open the page with the browser console and trigger the action. The console must show no withSyncEvent deprecation warning, and the default action of the event must still be prevented.

## Applies to

Store actions that are called from `data-wp-on--event`, `data-wp-on-window--event` or `data-wp-on-document--event` and use the listed event members. Combine it with a generator function when the action also awaits.
