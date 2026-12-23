---
slug: hook-action-vs-filter
title: "Action or filter: an action does something, a filter returns a changed value"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/plugins/hooks/"
summary: "do_action() runs callbacks and returns nothing; apply_filters() passes a value through the callbacks and returns the result, so the callback type must match the hook type."
fix: "Use add_action for code that reacts to an event, add_filter for code that changes a value and returns it; take the type from the hook documentation."
aliases: ["action vs filter", "do_action vs apply_filters", "add_action or add_filter", "difference action filter wordpress", "hook return value", "which hook type"]
updated: 2026-12-20
---

## Why

Both kinds share one registry, and `add_action()` simply calls `add_filter()`, so using the wrong name does not raise an error and a callback added with `add_action()` on a filter still changes the value. It only hides the intent. The real difference is in what the caller does. `do_action()` calls each callback and ignores what comes back; it returns nothing. `apply_filters()` hands the first argument to the first callback, passes the return value to the next, and returns the last result. A function on a filter must therefore return the value, always, on every path. A function that forgets the `return` hands `null` on, and the value is gone. A function on an action cannot change anything by returning. The hook documentation names the type and lists the arguments in order.

## Wrong

```php
<?php
// the_title is a filter: without a return the title becomes empty.
add_filter( 'the_title', function ( $title ) {
	$title .= '!';
} );
```

## Right

```php
<?php
add_filter( 'the_title', function ( $title ) {
	return $title . '!';
} );
```

## Test

Load a page that shows the title. With the Wrong version the title is empty. With the Right version it ends with an exclamation mark. Use `add_action()` for events such as `save_post`, where the return value is not used.

## Applies to

All hooks. The reference page of each hook starts with "Fires" (action) or "Filters" (filter).
