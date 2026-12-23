---
slug: php-typed-hook-callback-type-error
title: "Type declarations on hook callback parameters throw TypeError when WordPress passes another type"
type: ai-mistake
status: released
wordpress: {}
source: "https://developer.wordpress.org/plugins/hooks/filters/"
summary: "A callback declared with string $value fails with a TypeError when a filter passes null, an array or an object; strict_types in your file only tightens the return type."
fix: "Leave a filter parameter untyped or use a union with the types WordPress can pass, check the type inside, and return the unchanged value for types you do not handle."
aliases: ["TypeError must be of type string", "filter callback type declaration", "add_filter string type", "strict_types plugin", "argument must be of type string null given", "hook callback typed parameter"]
updated: 2026-12-20
---

## Why

A filter value is whatever the code that applies the filter has. Many core filters pass false, an empty string, null or an array on some paths, and other plugins may change the value before your callback runs. WordPress calls your callback from `class-wp-hook.php`, which does not use strict types, and for parameters the calling file decides. So a scalar is converted (the integer 5 becomes "5" for a `string` parameter), but null, an array or an object given to a user function with a scalar type throws `TypeError`, and the error stops the request. `declare( strict_types=1 )` in your file only tightens the return type: `: string` fails when the code returns null, false or a number on some branch. This is typical for models, which add types to every function.

## Wrong

```php
<?php
declare( strict_types=1 );

add_filter( 'acme_label', function ( string $label ): string {
	return strtoupper( $label );
} );
```

## Right

```php
<?php
add_filter( 'acme_label', function ( $label ) {
	return is_string( $label ) ? strtoupper( $label ) : $label;
} );
```

## Test

Apply the filter with `null`: `apply_filters( 'acme_label', null )`. The wrong callback throws "must be of type string, null given"; the right one returns the value unchanged.

## Applies to

Callbacks for `add_filter()` and `add_action()`. Types on your own internal methods, called with values you control, are fine.
