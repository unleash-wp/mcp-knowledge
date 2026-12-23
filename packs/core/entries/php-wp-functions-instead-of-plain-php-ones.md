---
slug: php-wp-functions-instead-of-plain-php-ones
title: "unlink, parse_url, strip_tags and rand where WordPress has its own function"
type: ai-mistake
status: released
wordpress:
  min: "4.7"
source: "https://developer.wordpress.org/reference/functions/wp_delete_file/"
summary: "For a few plain PHP functions WordPress ships a wrapper that is safer or gives the same result everywhere: wp_delete_file(), wp_parse_url(), wp_strip_all_tags(), wp_rand(). Plugin Check reports the plain ones."
fix: "Use wp_delete_file() for unlink(), wp_parse_url() for parse_url(), wp_strip_all_tags() for strip_tags(), wp_rand() for rand() and mt_rand(), and WP_Filesystem for other file changes."
aliases: ["WordPress.WP.AlternativeFunctions", "AlternativeFunctions", "unlink", "wp_delete_file", "parse_url", "wp_parse_url", "strip_tags", "wp_strip_all_tags", "rand mt_rand", "wp_rand", "WP_Filesystem", "fopen fwrite rename chmod", "use WordPress function instead", "Plugin Check alternative function"]
updated: 2026-12-20
---

## Why

An AI writes the plain PHP function it knows best, and the coding standards then warn that WordPress has a better one. What each wrapper adds in the 7.2 source:

- `wp_delete_file( $file )` runs the `wp_delete_file` filter on the path before it calls `unlink()`, and returns false for an empty path (`functions.php`). Since 4.2.
- `wp_parse_url( $url, $component )` works around PHP versions that handle a URL without a scheme but with a `:` in the query differently, and returns what `parse_url()` returns (`http.php`). Since 4.4; the component argument since 4.7.
- `wp_strip_all_tags( $text )` first removes `<script>` and `<style>` elements with their contents, then strips the tags and trims the result. `strip_tags()` keeps the script text (`formatting.php`). Since 2.9.
- `wp_rand( $min, $max )` uses `random_int()` when it is available (`pluggable.php`) and is the replacement the standards ask for instead of `rand()` and `mt_rand()`. It is still not a way to make secrets; see `predictable-token-or-key`.
- Changing files other than deleting them, such as `rename()`, `chmod()`, `mkdir()` or writing with `fopen()` and `fwrite()`, should go through the `WP_Filesystem` API (`move()`, `chmod()`, `put_contents()` and others in `class-wp-filesystem-base.php`), which uses the connection method the site is configured for. Uploads and plugin data belong in the uploads folder, from `wp_upload_dir()`.

Plugin Check leaves three functions out of this rule: `json_encode()`, `file_get_contents()` and `file_put_contents()`. For a remote address use the HTTP API, and `wp_json_encode()` copes with text that is not valid UTF-8 (`php-json-encode-fails-on-bad-utf8`).

## Wrong

```php
<?php
unlink( $path );
$host = parse_url( $url, PHP_URL_HOST );
$text = strip_tags( $html );
$pick = mt_rand( 1, 10 );
```

## Right

```php
<?php
wp_delete_file( $path );
$host = wp_parse_url( $url, PHP_URL_HOST );
$text = wp_strip_all_tags( $html );
$pick = wp_rand( 1, 10 );
```

## Test

Run Plugin Check on the Wrong code: each of the four calls is reported. After the change the report is clean. Call both `strip_tags()` and `wp_strip_all_tags()` on `<p>a</p><script>alert(1)</script>`: the first returns `aalert(1)`, the second returns `a`.

## Applies to

Plugin and theme code. A small command line script that runs outside WordPress cannot call these functions.
