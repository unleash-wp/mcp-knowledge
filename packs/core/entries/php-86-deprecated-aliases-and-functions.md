---
slug: php-86-deprecated-aliases-and-functions
title: "Code that PHP 8.6 deprecates: is_integer, doubleval, spl_object_hash, mb_ereg and more"
type: change
status: released
wordpress: {}
source: "https://www.php.net/manual/en/migration86.deprecated.php"
summary: "PHP 8.6 deprecates is_integer, is_long, is_double, doubleval, spl_object_hash, the mb_ereg family, strcoll, metaphone, a third argument to define(), and return inside finally; most have a plain replacement that also runs on old PHP."
fix: "Write is_int, is_float, floatval and spl_object_id, preg_* with the u modifier instead of mb_ereg*, define() with two arguments, and no return inside finally."
aliases: ["PHP 8.6 deprecations", "is_integer deprecated", "is_long deprecated", "is_double deprecated", "doubleval deprecated", "spl_object_hash deprecated", "spl_object_id", "mb_ereg deprecated", "define case_insensitive argument", "return in finally deprecated", "strcoll deprecated", "metaphone deprecated", "php deprecation notices plugin"]
signals:
  - match: '(?<![>:\w$])(?:is_integer|is_long|is_double|doubleval|spl_object_hash)\s*\('
    class: context
    language: php
    condition: "the call is the PHP function, not a method or a function of the project with the same name"
updated: 2026-12-20
---

## Why

The PHP manual lists what 8.6 deprecates, and several items hit ordinary WordPress code, especially code written from older examples. The type aliases `is_double()`, `is_long()`, `is_integer()` and `doubleval()` behave exactly like `is_float()`, `is_int()` and `floatval()`; the first group now emits a deprecation notice. `spl_object_hash()` is deprecated as well: since PHP 8.1 it only reformats `spl_object_id()`, and two such strings can compare loosely equal because both are numeric strings; use `spl_object_id()`, which core itself does since 7.1. The `mb_ereg*` family (`mb_ereg()`, `mb_ereg_replace()`, `mb_split()` and the others), `mb_regex_encoding()` and the related INI settings are deprecated because the Oniguruma library behind them is no longer maintained, and the functions will go in PHP 9.0; the manual points to PCRE functions with the `u` modifier. `strcoll()` and the `SORT_LOCALE_STRING` flag, and `metaphone()`, are deprecated too. Passing a third argument to `define()` is deprecated, since case-insensitive constants have not existed since PHP 8.0. A `return` inside a `finally` block is deprecated at compile time, because it silently discards an exception from the `try` or `catch` block. Passing an object to `array_walk()`, `array_walk_recursive()` or `http_build_query()` is deprecated: call `get_object_vars()` first. A notice in a plugin shows in logs and, with `WP_DEBUG_DISPLAY`, on screen, so replace these on code that may run on 8.6. The simple replacements (`is_int()`, `is_float()`, `floatval()`, `spl_object_id()`, `preg_*`) also work on older PHP, so there is no version check to write; `strcoll()` has no such drop-in, its replacement `Collator::compare()` needs the intl extension.

## Wrong

```php
<?php
function acme_is_whole_number( $value ) {
	return is_integer( $value ) || is_long( $value );
}

function acme_to_price( $value ) {
	return doubleval( $value );
}

function acme_object_key( $item ) {
	return spl_object_hash( $item );
}
```

## Right

```php
<?php
function acme_is_whole_number( $value ) {
	return is_int( $value );
}

function acme_to_price( $value ) {
	return floatval( $value );
}

function acme_object_key( $item ) {
	return spl_object_id( $item );
}
```

## Test

Run the code on PHP 8.6 with `error_reporting( E_ALL )`: the wrong version logs a deprecation notice per call, the right one logs nothing.

## Applies to

Plugins and themes that run on PHP 8.6 or later; WordPress itself still supports older PHP versions, and the replacements work on them. The manual page is the full list: it also names, among others, `let` and `is` as names of classes and functions, the CSV methods of `SplFileObject`, `ArrayIterator` sort methods, and return values from `__construct()` and `__destruct()`.
