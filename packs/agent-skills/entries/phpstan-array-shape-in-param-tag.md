---
slug: phpstan-array-shape-in-param-tag
title: "Array arguments typed as a bare array"
type: guide
status: trunk
wordpress: {}
source: "https://github.com/WordPress/wordpress-develop/blob/trunk/tests/phpstan/README.md"
summary: "A param tag with only array hides the keys, so describe known keys with a phpstan-param array shape, which takes precedence over other documentation."
aliases: ["phpstan array shape", "hash notation", "@phpstan-param", "array{", "type args array", "wp_parse_args phpstan", "options array type"]
updated: 2026-12-20
---

## Why

WordPress documents the contents of an array argument as a hash notation: a nested list of `@type` tags. PHPStan reads that as free text, so the value stays a plain `array` and nothing inside it is typed. Core development on trunk (7.3-alpha) ships a bridge that turns the hash into an array shape for its own analysis. That bridge is not active in a plugin project, so write the shape yourself with `@phpstan-param`. A tag written by hand always wins over the derived one in core's setup, because notation cannot express every case, such as a function that returns one of two shapes.

Keys of a parameter hash are optional, since callers pass what they need and defaults fill the rest. A shape that marks every key as required makes valid calls look wrong.

## Wrong

```php
<?php
/**
 * @param array $args Options for the card.
 */
function acme_card( array $args = array() ): string {
	$args = wp_parse_args( $args, array( 'title' => '', 'limit' => 5 ) );
	return str_repeat( $args['title'], $args['limit'] );
}
```

## Right

```php
<?php
/**
 * @param array $args Options for the card.
 * @phpstan-param array{title?: string, limit?: int} $args
 */
function acme_card( array $args = array() ): string {
	$args = wp_parse_args( $args, array( 'title' => '', 'limit' => 5 ) );
	return str_repeat( $args['title'], $args['limit'] );
}
```

## Test

Pass a wrong type for `limit` in a test call and confirm that PHPStan reports it. Call the function without arguments and with only one key, and confirm that neither is reported.

## Applies to

PHP code with array options, hook arguments and return values that have known keys. By reference parameters need care, because a shape there becomes a contract for the caller's variable.
