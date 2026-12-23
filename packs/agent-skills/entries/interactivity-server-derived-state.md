---
slug: interactivity-server-derived-state
title: "Derived state defined only in JavaScript"
type: guide
status: released
wordpress:
  min: "6.6"
source: "https://developer.wordpress.org/block-editor/reference-guides/interactivity-api/core-concepts/server-side-rendering/"
summary: "A derived value that a directive reads in the first HTML, such as state.hasFruits, must also be set in PHP with wp_interactivity_state(), or the server cannot render it and the page shifts on load."
fix: "Put the value, or a closure that computes it, into wp_interactivity_state()."
aliases: ["derived state", "wp_interactivity_state", "hidden attribute", "Layout Shift Interactivity", "Closure State"]
updated: 2026-12-20
---

## Why

JavaScript getters do not run on the server. If `state.hasFruits` exists only as a getter in the store, the server cannot evaluate `data-wp-bind--hidden="!state.hasFruits"`. The attribute is missing from the first HTML, so a message that should be hidden shows until the script loads and then jumps away. Define the same value in PHP. A fixed value or a computed one works when the value is the same everywhere. A closure works when it depends on the context of a loop, and inside it `wp_interactivity_get_context()` returns the current item. Keep the PHP logic equal to the getter.

## Wrong

```php
<?php
wp_interactivity_state( 'acme', array(
	'fruits' => array( 'Apple', 'Banana' ),
) );
```

## Right

```php
<?php
$fruits = array( 'Apple', 'Banana' );

wp_interactivity_state( 'acme', array(
	'fruits'    => $fruits,
	'hasFruits' => count( $fruits ) > 0,
) );
```

## Test

Load the page with JavaScript disabled and check that the empty message carries the `hidden` attribute when the list holds items. Compare with the page after JavaScript loads: nothing may move.

## Applies to

State that directives read during the first render. `wp_interactivity_get_context()` exists since WordPress 6.6.
