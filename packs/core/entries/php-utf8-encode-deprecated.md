---
slug: php-utf8-encode-deprecated
title: "utf8_encode() and utf8_decode() are deprecated in PHP 8.2"
type: ai-mistake
status: released
wordpress: {}
source: "https://www.php.net/manual/en/function.utf8-encode.php"
summary: "PHP 8.2 deprecated utf8_encode() and utf8_decode(). They only convert between ISO-8859-1 and UTF-8, so text in another encoding is damaged."
fix: "Use mb_convert_encoding() (needs mbstring): ( $text, 'UTF-8', 'ISO-8859-1' ) for utf8_encode(), ( $text, 'ISO-8859-1', 'UTF-8' ) for utf8_decode()."
aliases: ["utf8_encode", "utf8_decode", "PHP 8.2 deprecation", "convert to UTF-8", "broken umlauts"]
signals:
  - match: '(?<![\w>$:])(?<!function )utf8_(?:en|de)code\s*\('
    class: context
    language: php
    stripStrings: true
    condition: "Does this code run on PHP 8.2 or newer, now or later?"
updated: 2026-12-24
---

## Why

Both functions assume that one side is ISO-8859-1, which their names do not say. Text that already is UTF-8 gets encoded twice. PHP writes a deprecation notice from 8.2 on and plans to remove them in PHP 9. `mb_convert_encoding()` replaces both, with the two encodings in the order target, source. It belongs to the mbstring extension of PHP, which a server may not have, so name it as a requirement of the plugin or test with `function_exists()` first.

## Wrong

```php
<?php
$name = utf8_encode( $name );
```

## Right

```php
<?php
$name = mb_convert_encoding( $name, 'UTF-8', 'ISO-8859-1' ); // Was utf8_encode().
$old  = mb_convert_encoding( $name, 'ISO-8859-1', 'UTF-8' ); // Was utf8_decode().
```

## Test

Run the code on PHP 8.2 or newer with `WP_DEBUG` on. No deprecation notice may show, and a name with an umlaut from an ISO-8859-1 file must read correctly.

## Applies to

All PHP code of plugins and themes. If the source is already UTF-8, remove the call instead of replacing it.
