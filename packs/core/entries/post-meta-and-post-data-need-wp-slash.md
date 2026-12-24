---
slug: post-meta-and-post-data-need-wp-slash
title: "update_post_meta() and wp_insert_post() remove backslashes: pass values through wp_slash()"
type: ai-mistake
status: released
wordpress: {}
topic: database
source: "https://developer.wordpress.org/reference/functions/update_post_meta/"
summary: "update_post_meta(), wp_insert_post() and wp_update_post() with an array expect slashed data and unslash it, so backslashes disappear and stored JSON can no longer be decoded."
fix: "Wrap every value in wp_slash() unless it is still the raw, slashed $_POST or $_GET value, and do not do it for update_option()."
aliases: ["wp_slash", "backslash lost in post meta", "JSON in post meta broken", "json_decode returns null post meta", "wp_unslash", "wp_insert_post backslash"]
signals:
  - match: '\b(?:add|update)_(?:post|user|term|comment)_meta\s*\([^;]{0,200}?,\s*(?:wp_)?json_encode\s*\('
    class: context
    language: php
    stripStrings: true
    condition: "Can the encoded data hold a quote, a backslash, a line break, a tab or any character outside ASCII?"
updated: 2026-12-24
---

## Why

For historical reasons these functions expect data as it arrives in `$_POST`, with slashes added, and call `wp_unslash()` before they write. A value that your code built or read itself has no such slashes, so its real backslashes are removed. `C:\Users` becomes `C:Users`, and JSON with a quote or an umlaut in it (`\"`, `\u00fc`) is damaged. Nothing reports it, and it only shows with values that contain a backslash. Options are different: `update_option()` stores the value as it is.

## Wrong

```php
<?php
$data = array( 'quote' => 'Say "hi"' );
update_post_meta( $post_id, '_my_plugin_data', wp_json_encode( $data ) );
```

## Right

```php
<?php
$data = array( 'quote' => 'Say "hi"' );
update_post_meta( $post_id, '_my_plugin_data', wp_slash( wp_json_encode( $data ) ) );
```

## Test

Read the value back with `json_decode( get_post_meta( $post_id, '_my_plugin_data', true ), true )`. The wrong code gives `null`, and the right code gives the array.

## Applies to

`add_post_meta()`, `update_post_meta()` and the other metadata functions, `wp_insert_post()` and `wp_update_post()`. Parameters of a `WP_REST_Request` are not slashed and need `wp_slash()`. It works on strings and arrays and leaves objects as they are, so backslashes inside object properties are still lost. A value taken from `$_POST` that was already passed through `wp_unslash()` needs `wp_slash()` again.
