---
slug: php-requires-header-and-newer-language-features
title: "Requires PHP in the plugin header must match the language features the code uses"
type: ai-mistake
status: released
wordpress:
  min: "5.3"
source: "https://developer.wordpress.org/plugins/plugin-basics/header-requirements/"
summary: "WordPress only blocks activation on an old PHP if the plugin header says so; code with match, enums or readonly properties on a PHP that lacks them ends in a parse error."
fix: "Set Requires PHP in the plugin header to the oldest version that runs every language feature used, and test with that version."
aliases: ["Requires PHP", "plugin header requires php", "minimum php version plugin", "match expression php 8", "enum readonly php 8.1", "parse error unexpected match", "php version check plugin"]
updated: 2026-12-20
---

## Why

Since WordPress 5.3 the plugin header field `Requires PHP` is checked on install and activation: a site that runs an older PHP gets a message and the plugin is not activated. Without the field there is no check, and a file with newer syntax fails with a parse error that can take the whole site down. Syntax cannot be polyfilled. Facts from the PHP manual: `match`, named arguments, constructor promotion, union types and the `?->` operator need PHP 8.0; enums, `readonly` properties, first-class callable syntax and `never` need 8.1; `readonly` classes need 8.2; typed class constants need 8.3; property hooks need 8.4. WordPress 7.2 itself supports PHP 7.4 and later. Some newer functions are polyfilled by core, for example `str_contains()` since 5.9 and `array_first()` since 6.9, so those do not raise the minimum.

## Wrong

```php
<?php
/*
 * Plugin Name: Acme
 * Version:     1.0.0
 */
enum Acme_Mode: string { case Fast = 'fast'; }
```

## Right

```php
<?php
/*
 * Plugin Name: Acme
 * Version:     1.0.0
 * Requires PHP: 8.1
 */
enum Acme_Mode: string { case Fast = 'fast'; }
```

## Test

Run `php -l` on every file with the PHP version named in the header; it must pass. On a lower version `php -l` fails on the first new construct.

## Applies to

Plugin headers (the theme header has the same field). The version string is a plain number such as 7.4 or 8.1.
