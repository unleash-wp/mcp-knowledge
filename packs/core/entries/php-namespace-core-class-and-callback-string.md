---
slug: php-namespace-core-class-and-callback-string
title: "In a namespaced plugin, core classes need a leading backslash and callback strings need the full name"
type: ai-mistake
status: released
wordpress: {}
source: "https://www.php.net/manual/en/language.namespaces.fallback.php"
summary: "Inside a namespace, new WP_Query refers to Acme\\WP_Query and fails; a function name in a string passed to add_action is resolved without the namespace."
fix: "Write \\WP_Query, \\WP_Error, \\Exception, or add use statements; use __NAMESPACE__ . '\\name' or an array callable for callbacks."
aliases: ["Class not found in namespace", "new WP_Query namespace", "namespace add_action callback", "WP_Error namespace backslash", "use WP_Query", "callback string namespace", "call_user_func namespace"]
updated: 2026-12-20
---

## Why

PHP falls back to the global function when a function name inside a namespace does not exist there, but it never does so for classes. In a namespaced file `new WP_Query()` means `Acme\WP_Query`, which does not exist, and PHP stops with `Class "Acme\WP_Query" not found`. A type declaration with a missing class throws a `TypeError` when the function is called. The quiet cases are worse: `$e instanceof Exception` is false, and `catch ( Exception $e )` catches nothing, because both name `Acme\Exception`, so the exception goes on unhandled. Callbacks given as strings are looked up as written, not relative to the namespace, so `add_action( 'init', 'setup' )` looks for a global `setup()`. Use the fully qualified name, the `::class` constant, or an array callable.

## Wrong

```php
<?php
namespace Acme\Plugin;

function setup() {
	$query = new WP_Query( array( 'post_type' => 'page' ) );
}
add_action( 'init', 'setup' );
```

## Right

```php
<?php
namespace Acme\Plugin;

use WP_Query;

function setup() {
	$query = new WP_Query( array( 'post_type' => 'page' ) );
}
add_action( 'init', __NAMESPACE__ . '\\setup' );
```

## Test

Load the plugin and trigger `init`. The wrong version reports a missing class or an invalid callback; the right one runs. In PHP, `namespace Acme; new WP_Missing();` names `Acme\WP_Missing` in the error.

## Applies to

Any plugin or theme file that declares a namespace. Core functions such as `add_action()` need no backslash.
