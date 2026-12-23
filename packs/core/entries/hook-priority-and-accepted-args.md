---
slug: hook-priority-and-accepted-args
title: "Hook priority and accepted_args: lower numbers run first, and callbacks get one argument by default"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/plugins/hooks/"
summary: "add_action( $hook, $callback, $priority = 10, $accepted_args = 1 ) runs lower priorities first and passes only the first argument unless accepted_args is raised."
fix: "Raise accepted_args to the number of parameters the callback reads, and choose the priority from what must run before or after it."
aliases: ["accepted_args", "add_action priority", "add_filter 4th parameter", "callback only gets one argument", "hook priority order", "wordpress hook arguments", "too few arguments passed"]
updated: 2026-12-20
---

## Why

The third argument of `add_action()` and `add_filter()` is the priority (default 10). Callbacks run from the lowest number to the highest, and callbacks with the same priority run in the order they were added. The fourth argument is the number of arguments passed to the callback, and its default is 1. A callback that declares `$post, $update` but is added without `accepted_args` gets only the first value, and PHP then throws an ArgumentCountError for a required second parameter (in a user function) or the parameter is missing. A priority of 1 or PHP_INT_MIN does not guarantee being first, other plugins can use the same number. Read the hook page for the argument list and its order.

## Wrong

```php
<?php
add_action( 'save_post', 'acme_on_save' ); // Passes only $post_id.

function acme_on_save( $post_id, $post, $update ) {
	// ArgumentCountError: too few arguments.
}
```

## Right

```php
<?php
add_action( 'save_post', 'acme_on_save', 10, 3 );

function acme_on_save( $post_id, $post, $update ) {
	// All three values arrive.
}
```

## Test

Run the save once. The wrong version stops with "Too few arguments to function acme_on_save()". In a small PHP check with the core `plugin.php`, a filter added at priority 5 ran before the ones at 10, and a callback with the default `accepted_args` received one argument (`func_num_args()` was 1).

## Applies to

All `add_action()` and `add_filter()` calls, for closures and methods as well as function names.
