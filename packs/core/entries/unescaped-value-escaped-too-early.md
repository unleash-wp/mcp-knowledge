---
slug: unescaped-value-escaped-too-early
title: "Value escaped on an earlier line, then echoed without escaping"
type: ai-mistake
status: released
wordpress:
  min: "2.8"
source: "https://developer.wordpress.org/apis/security/escaping/"
summary: "Escape at the moment you print, not when you fill a variable. A value escaped earlier can change before the echo, and a scanner or reviewer cannot tell at a glance that the echo is safe."
fix: "Call the escaping function inside the echo, with the one that fits the place: esc_html(), esc_attr(), esc_url(), or esc_html__() for translated text."
aliases: ["escape late", "late escaping", "echo without escaping", "esc_html__", "esc_html_e", "escape output", "Plugin Check late escaping", "EscapeOutput", "output not escaped", "escaping translated strings", "escape whole attribute", "absint output"]
updated: 2026-12-20
---

## Why

An AI often cleans a value where it first appears, `$title = esc_html( $title );`, and later prints `$title` bare. The WordPress handbook calls this acceptable but not good, and Plugin Check and the coding standards report the bare echo. The reasons: a reader sees at once that `echo esc_html( $title )` is safe, nothing can change the variable between the escape and the output, and automatic scanners can check it.

Pick the function for the place the value lands: `esc_html()` between tags, `esc_attr()` inside an attribute, `esc_url()` for every address, `esc_textarea()` in a textarea, `wp_kses_post()` when some HTML must stay. Escape a whole attribute value once, `esc_attr( $prefix . '-box' . $id )`, not each part. A number is made safe by a cast such as `absint()` or `(int)`.

Translated text has combined helpers that translate and escape in one call: `esc_html__()` returns the text and `esc_html_e()` echoes it (`l10n.php`), with `esc_attr__()` and `esc_attr_e()` for attributes. Plain `__()` and `_e()` do not escape.

Escaping early is only fine when late escaping cannot work, for example for generated script code. Then the handbook asks you to name the variable with a suffix like `_escaped` or `_safe`, or to make the function return only safe HTML.

## Wrong

```php
<?php
$title = esc_html( $title );
// ... other code that may touch $title ...
echo '<h2>' . $title . '</h2>';
_e( 'Save changes', 'acme' );
```

## Right

```php
<?php
echo '<h2>' . esc_html( $title ) . '</h2>';
esc_html_e( 'Save changes', 'acme' );
```

## Test

Run Plugin Check or PHPCS with the WordPress standard on the Wrong code: the echo and the `_e()` call are reported. After the change the report is clean. Add a line that appends `$_GET['x']` to `$title` before the echo: the Wrong code prints it unescaped, the Right code still escapes it.

## Applies to

Every PHP output in plugins and themes. The functions exist in all supported versions; `esc_xml()` needs 5.5.
