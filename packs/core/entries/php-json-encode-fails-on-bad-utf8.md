---
slug: php-json-encode-fails-on-bad-utf8
title: "json_encode returns false for invalid UTF-8; wp_json_encode cleans the data first"
type: ai-mistake
status: released
wordpress:
  min: "4.5"
source: "https://developer.wordpress.org/reference/functions/wp_json_encode/"
summary: "json_encode() returns false when a string is not valid UTF-8, which then prints as an empty value or empty script data; wp_json_encode() checks and repairs the value before it gives up."
fix: "Use wp_json_encode() for output and storage, and treat a false result as an error."
aliases: ["wp_json_encode", "json_encode returns false", "Malformed UTF-8 characters", "json_encode vs wp_json_encode", "json_encode empty output", "json_last_error"]
updated: 2026-12-20
---

## Why

PHP's `json_encode()` returns `false` when it meets invalid UTF-8 (the error is "Malformed UTF-8 characters, possibly incorrectly encoded") or when the nesting is too deep. Data in WordPress comes from databases and imports with older character sets, so one bad byte in a post title can turn a whole response into an empty string. `wp_json_encode()` (since 4.1) calls `json_encode()` first and, on failure, converts the value to valid UTF-8 and tries again. It can still return `false`, for example when the depth is exceeded, so the result needs a check before it is printed in a script or stored. For data handed to a script, `wp_add_inline_script()` is better than printing the JSON by hand.

## Wrong

```php
<?php
echo '<script>var acme = ' . json_encode( $data ) . ';</script>'; // "var acme = ;" on bad UTF-8.
```

## Right

```php
<?php
$json = wp_json_encode( $data );
if ( false === $json ) {
	$json = '{}';
}
wp_add_inline_script( 'acme-script', 'var acme = ' . $json . ';', 'before' );
```

## Test

Encode `array( 'a' => "\xB1" )`. `json_encode()` returns false; `wp_json_encode()` returns a string. In PHP, `var_dump( json_encode( "\xB1" ) );` prints `bool(false)`.

## Applies to

All PHP code in plugins and themes on WordPress 4.1 and later that encodes data for output, options or HTTP bodies.
