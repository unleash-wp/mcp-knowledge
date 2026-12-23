---
slug: hook-remove-callback-needs-same-instance-priority-and-timing
title: "remove_action and remove_filter only work with the same callback, the same priority and after it was added"
type: ai-mistake
status: released
wordpress: {}
source: "https://developer.wordpress.org/reference/functions/remove_filter/"
summary: "remove_action() returns false and removes nothing when the priority differs, when the callback is a new closure or a different object, or when it runs before the callback was added."
fix: "Remove on a hook that fires later than the add, with the exact priority, and keep a reference to the object or the closure you need to remove."
aliases: ["remove_action not working", "remove_filter class method", "remove closure hook", "remove_action priority", "remove_action returns false", "unhook plugin action", "remove anonymous function hook"]
updated: 2026-12-20
---

## Why

`remove_action()` and `remove_filter()` look up the callback by its identity at one priority. The default priority is 10, so a callback added at 20 is not found and the function returns `false`. A function name works, a method needs the same object (`array( $object, 'method' )`), and a closure needs the very same Closure object. Writing a second closure with the same body does not match it. The call also has to run after the `add_action()` call, usually on a later hook or at a later priority; removing before the add returns false and the callback is added afterwards. Use the return value while testing. For a class that never gives out its instance, WordPress offers no way to remove its callback.

## Wrong

```php
<?php
// Plugin A: add_action( 'wp_footer', array( $this, 'print_badge' ), 20 );

add_action( 'init', function () {
	remove_action( 'wp_footer', array( Acme_Badge::instance(), 'print_badge' ) ); // Priority 10: no match.
} );
```

## Right

```php
<?php
add_action( 'wp_loaded', function () {
	remove_action( 'wp_footer', array( Acme_Badge::instance(), 'print_badge' ), 20 );
} );
```

## Test

Call `var_dump( remove_action( ... ) )`. It must print `bool(true)`. In a check with core `plugin.php`, removing a method added at priority 20 without the priority returned false, with priority 20 it returned true, and an equal-looking new closure returned false.

## Applies to

Removing core, theme or plugin callbacks, in any request type.
