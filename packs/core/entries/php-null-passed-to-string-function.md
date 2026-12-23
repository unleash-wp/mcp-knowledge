---
slug: php-null-passed-to-string-function
title: "Passing null to strlen, trim, str_replace and other string functions is deprecated since PHP 8.1"
type: ai-mistake
status: released
wordpress: {}
source: "https://www.php.net/manual/en/migration81.deprecated.php"
summary: "Since PHP 8.1 passing null to a non-nullable parameter of a built-in function raises a deprecation notice; values from wp_parse_url(), array lookups and json_decode() are often null."
fix: "Cast or default the value before the call, for example (string) $value or $value ?? '', and check for null where it means 'missing'."
aliases: ["Passing null to parameter", "strlen null deprecated", "trim null deprecated", "str_replace null deprecated", "null to string function", "php 8.1 deprecation notice", "htmlspecialchars null", "strpos null"]
updated: 2026-12-20
---

## Why

Before PHP 8.1 a built-in function quietly turned null into an empty string, an integer or false. Since 8.1 this raises "Passing null to parameter #1 ($string) of type string is deprecated". It still works, but every request that reaches the line writes a notice, and a later PHP version is expected to make it an error. In WordPress code null shows up often: `wp_parse_url( $url, PHP_URL_QUERY )` returns null when the part is missing, `$_GET['page'] ?? null`, `json_decode()` of an empty body, and properties of objects that were never set. Code that was written for PHP 7 and copied by a model passes these values straight to `strlen()`, `trim()`, `strpos()`, `str_replace()` or `htmlspecialchars()`.

## Wrong

```php
<?php
$query = wp_parse_url( $url, PHP_URL_QUERY ); // null when there is no query string.
if ( strlen( $query ) > 0 ) {
	$clean = trim( $query );
}
```

## Right

```php
<?php
$query = (string) wp_parse_url( $url, PHP_URL_QUERY );
if ( '' !== $query ) {
	$clean = trim( $query );
}
```

## Test

Run the code with `error_reporting( E_ALL )` and `WP_DEBUG` on, on PHP 8.1 or later, with an input that leaves the value out. The wrong version logs a deprecation notice; the right one does not. In PHP, `php -r 'echo strlen( null );'` prints the notice.

## Applies to

All plugin and theme code on PHP 8.1 and later. Built-in functions only: your own functions with untyped parameters accept null as before.
