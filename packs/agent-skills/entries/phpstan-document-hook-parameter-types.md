---
slug: phpstan-document-hook-parameter-types
title: "Filters without a documented value type read as mixed"
type: guide
status: trunk
wordpress: {}
source: "https://github.com/WordPress/wordpress-develop/blob/trunk/tests/phpstan/README.md"
summary: "PHPStan types the value returned by apply_filters from the first param tag of the hook docblock, so an undocumented filter returns mixed."
fix: "Add a docblock above the hook with a param tag for the filtered value and one per further argument."
aliases: ["apply_filters mixed", "hook docblock", "phpstan apply_filters", "do_action param count", "hook documentation", "szepeviktor phpstan-wordpress", "wordpress.hookDocMissing"]
updated: 2026-12-20
---

## Why

A filter passes at least the value being filtered, so the first `@param` of its docblock is the type of that value. The PHPStan setup of core development on trunk (7.3-alpha) is adapted from the szepeviktor extension, which plugins can install; both give `apply_filters()` and its variants the return type of that tag instead of `mixed`. It assumes that callbacks honour the documented type. Without the docblock, every use of the filtered value needs a cast or a guard, or the analysis reports nothing useful.

Core adds two rules of its own on top of this, active only in its setup: every hook call needs a docblock or a reference comment, and a hook has to be fired with as many arguments as it documents. Extra arguments are dropped silently, and fewer can cause an argument count error in a callback registered for the documented count.

## Wrong

```php
<?php
return apply_filters( 'acme_price_formatted', $formatted, $price, $currency );
```

## Right

```php
<?php
/**
 * Filters the formatted price.
 *
 * @param string $formatted The formatted price.
 * @param float  $price     The raw price.
 * @param string $currency  The currency code.
 */
return apply_filters( 'acme_price_formatted', $formatted, $price, $currency );
```

## Test

Hover or dump the type of the returned value in the analysis: it must be `string` and not `mixed`. Remove one argument from the call and confirm that a tool with the count rule reports the mismatch.

## Applies to

Plugins that expose hooks and run PHPStan with a WordPress extension. Core's own extensions live in its repository, so a plugin needs the szepeviktor package for the same typing.
