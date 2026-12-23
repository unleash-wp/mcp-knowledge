---
slug: debug-hook-does-not-run
title: "An action or filter callback never runs"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/plugins/hooks/"
summary: "A callback that never runs is almost always registered too late, on a hook that does not fire in this request, under a wrong name or in a file that never loads."
fix: "Check in order: the file loads, the hook name is exact, did_action() shows the hook has not fired yet, has_action() finds the callback, and the request type fires that hook."
aliases: ["hook not firing", "add_action not working", "add_filter does nothing", "function never called", "callback not called", "init not running"]
updated: 2026-12-20
---

## Why

A hook only calls callbacks that were registered before it fires. `init` runs before `wp_loaded`, so code on `wp_loaded` that adds an `init` callback adds it too late and nothing happens, without any error. Other causes: a typo in the hook name or in its dynamic part such as `admin_post_{action}`, a file that returns early or is never included, admin-only hooks used on the front end, and a priority that lets another callback change the value first. A callback only gets as many arguments as the fourth parameter of `add_action()` says, and the default is one. `did_action()` tells how often a hook has fired and `has_action()` tells whether a callback is registered.

## Wrong

```php
<?php
add_action( 'wp_loaded', function () {
	add_action( 'init', 'acme_register_things' );
} );
```

## Right

```php
<?php
add_action( 'init', 'acme_register_things' );

error_log( 'acme: init fired ' . did_action( 'init' ) . ' times' );
error_log( 'acme: priority ' . var_export( has_action( 'init', 'acme_register_things' ), true ) );
```

## Test

Reload with logging on (see `debug-white-screen-critical-error`). The log must show `init fired 0 times` at the point where you register, and a priority number for the callback. A count above 0 means the hook has already run and the callback is too late. `false` means the callback is not registered at that point. Remove the logging lines afterwards.

## Applies to

All `add_action()` and `add_filter()` code. A filter callback must also return the value, or later callbacks receive `null`.
