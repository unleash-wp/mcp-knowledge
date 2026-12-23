---
slug: interactivity-watch-function
title: "Interactivity API watch(), state.url on the server and the deprecated state.navigation"
type: change
status: released
wordpress:
  min: "7.0"
source: "https://make.wordpress.org/core/2026/02/23/changes-to-the-interactivity-api-in-wordpress-7-0/"
summary: "WordPress 7.0 adds watch() to @wordpress/interactivity for store-level side effects, fills core/router state.url on the server, and deprecates state.navigation; 7.2 adds state.navigating as the replacement."
fix: "Use watch() for effects outside the DOM and keep the unwatch function; read state.url from the core/router store instead of window.location; stop using state.navigation.hasStarted and hasFinished."
aliases: ["watch interactivity", "interactivity watch function", "data-wp-watch store", "state.url core/router", "state.navigation hasStarted", "hasFinished", "track client navigation", "interactivity side effect"]
updated: 2026-12-20
---

## Why

`data-wp-watch` ties a callback to an element. `watch()` does the same without an element: it runs the callback at once and again whenever a reactive value read inside it changes. It returns an `unwatch` function that stops it. The callback can return a cleanup function, which runs before each new run and when `unwatch()` is called, so event listeners added inside it do not pile up.

The `core/router` store now has `state.url` filled on the server while directives are processed, so it is set on first load and changes only on the first client-side navigation. Combined with `watch()` it runs on every virtual page view, which suits analytics, and no check for an undefined first value is needed.

`state.navigation.hasStarted` and `hasFinished` were internal details of the loading bar. In 7.0 reading them logs a warning when `SCRIPT_DEBUG` is on, and they will stop working in a future version. WordPress 7.2 adds `state.navigating` and `state.initiator` as the supported way; they stay undefined until the first client-side navigation, so test them for truthiness.

## Right

```js
import { store, watch } from '@wordpress/interactivity';

const { state } = store( 'core/router' );

const unwatch = watch( () => {
	// Runs on load and after each client-side navigation.
	acmeTrackPageView( state.url );
} );

// Later, to stop tracking:
unwatch();
```

## Test

Load a page with the router active and click an internal link: the callback runs once on load and once per navigation, with the new URL. Call `unwatch()` in the console and check that further navigation no longer triggers it. With `SCRIPT_DEBUG` on, reading `state.navigation` shows a deprecation warning.

## Applies to

Interactivity API code on WordPress 7.0 and later. `watch()` does not exist before 7.0.
