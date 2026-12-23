---
slug: kses-html-api-parser-72
title: "wp_kses() output differs between the legacy parser and the HTML API parser"
type: change
status: released
wordpress:
  min: "7.2"
source: "https://developer.wordpress.org/reference/functions/wp_kses/"
summary: "WordPress 7.2 adds a wp_kses() built on the HTML API; in 7.2.0 it runs only when wp_kses_force_legacy_parser returns false, and it drops the text of script and style, escapes a lone <, completes entities and may reorder attributes."
fix: "Never compare, hash or snapshot sanitized HTML across versions; test your sanitizing code with wp_kses_force_legacy_parser returning true and false."
aliases: ["wp_kses_force_legacy_parser", "wp_sanitize_html_kses", "wp_kses html api", "wp_kses_post output changed", "kses script content removed", "kses rewrite 7.2", "sanitized html differs"]
updated: 2026-12-20
---

## Why

`wp_kses()` and its wrappers such as `wp_kses_post()` filter markup against a list of allowed tags and attributes. Since 7.2.0 the function contains a second implementation, `wp_sanitize_html_kses()`, built on the HTML API tokenizer. The filter `wp_kses_force_legacy_parser` decides which one runs. In the 7.2.0 source its default is `true`, so the old regex-based parser still runs unless a plugin or a later release returns `false`; the docblock speaks of opting out of the new one, so do not treat today's default as final. The two answers differ for the same input. Checked with the 7.2.0 files on `<p>x<script>alert(1)</script>y</p>`, the legacy parser keeps the script text and returns `<p>xalert(1)y</p>`, the new one returns `<p>xy</p>`. On `<p>a < b &amp c</p>` the new parser escapes the lone `<` to `&lt;` and completes `&amp` to `&amp;`. On `<img src="a.jpg" alt=hi>` it writes `alt` before `src`. Code that stores sanitized HTML and later compares or hashes it, snapshot tests of sanitized output, and filters that expect text inside `script` or `style` to survive can all change behavior when the parser flips. The `pre_kses` hooks still run in both modes.

## Wrong

```php
<?php
function acme_content_changed( $html, $stored_hash ) {
	return md5( wp_kses_post( $html ) ) !== $stored_hash;
}
```

## Right

```php
<?php
function acme_content_changed( $html, $stored_hash ) {
	return md5( $html ) !== $stored_hash;
}
```

## Test

Call your sanitizing path twice, once after `add_filter( 'wp_kses_force_legacy_parser', '__return_true' )` and once after `add_filter( 'wp_kses_force_legacy_parser', '__return_false' )`, and compare. The wrong version reports a change when only the parser differs.

## Applies to

`wp_kses()`, `wp_kses_post()`, `wp_kses_data()` and every function built on them on WordPress 7.2 and later. Escaping on output stays required; the parser decides what markup is kept, not whether a value is safe in a given context.
