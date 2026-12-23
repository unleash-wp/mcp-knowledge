---
slug: interactivity-router-navigating-state
title: "Show a loading state during client navigation: state.navigating and state.initiator"
type: change
status: released
wordpress:
  min: "7.2"
source: "https://make.wordpress.org/core/2026/11/17/changes-to-the-interactivity-api-in-wordpress-7-2/"
summary: "The core/router store has state.navigating, true while a client-side navigation runs, and state.initiator, the router region that started it; state.navigation.hasStarted and hasFinished are deprecated."
fix: "Read state.navigating and state.initiator from the core/router store, check them by truthiness, and add your own delay if a loading indicator must not flash on fast navigations."
aliases: ["state.navigation.hasStarted", "state.navigation.hasFinished", "state.navigating", "state.initiator", "router loading indicator", "interactivity navigate initiator", "actions.navigate initiator", "data-wp-router-region loading"]
updated: 2026-12-20
---

## Why

`state.navigation.hasStarted` and `hasFinished` of the `core/router` store were deprecated in 7.0. Since 7.2 the replacements exist. `state.navigating` is truthy while a client-side navigation is in progress, and `state.initiator` holds the id of the closest router region around the element whose directive called `actions.navigate()`, or `null` when nobody is known, as with back and forward. You can set it yourself with the `initiator` option of `actions.navigate()`. Both are `undefined` before the first client navigation and on pages where the router never loads, so test them by truthiness and not with `=== false` or `=== null`. `navigating` turns false one frame after the new content is in the DOM, while the promise of `navigate()` resolves earlier. `initiator` keeps its value after the navigation ends. A prefetch is not a navigation. One difference to `hasStarted`: that flag turned true only after 400 milliseconds and only with the `loadingAnimation` option, while `navigating` is true at once, so delay the indicator in your own code. `state.navigation` still works in 7.2 and will stop in a later version. The region is set with `data-wp-router-region="acme/quote"` on the wrapper, and `data-wp-class--is-loading="state.isLoading"` shows the state.

## Right

```js
import { store } from '@wordpress/interactivity';

const { state: router } = store( 'core/router' );

store( 'acme/quote', {
	state: {
		get isLoading() {
			return !! router.navigating && router.initiator === 'acme/quote';
		},
	},
} );
```


## Test

On 7.2 click a link that navigates inside the region: `is-loading` is set while the page loads and removed after. A link outside the region does not set it.

## Applies to

Plugins and blocks that use `@wordpress/interactivity-router` on WordPress 7.2 and later.
