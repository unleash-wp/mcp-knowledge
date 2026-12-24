---
slug: post-meta-and-post-data-need-wp-slash
title: "update_post_meta() and wp_insert_post() remove backslashes: pass values through wp_slash()"
type: ai-mistake
status: released
wordpress: {}
topic: database
source: "https://developer.wordpress.org/reference/functions/update_post_meta/"
summary: "update_post_meta(), wp_insert_post() and wp_update_post() expect slashed data and unslash it, so backslashes disappear and stored JSON can no longer be decoded."
fix: "Wrap values that do not come straight from the request in wp_slash(), and do not do it for update_option()."
aliases: ["wp_slash", "backslash lost in post meta", "JSON in post meta broken", "json_decode returns null post meta", "wp_unslash", "wp_insert_post backslash"]
updated: 2026-12-24
---

## Why

For historical reasons these functions expect data as it arrives in `$_POST`, with slashes added, and call `wp_unslash()` before they write. A value that your code built or read itself has no such slashes, so its real backslashes are removed. `C:\Users` becomes `C:Users`, and JSON with a quote or an umlaut in it (`\"`, `\u00fc`) is damaged. Nothing reports it, and it only shows with values that contain a backslash. Options are different: `update_option()` stores the value as it is.

## Wrong

```php
<?php
$data = wp_json_encode( array( 'quote' => 'Say "hi"' ) );
update_post_meta( $post_id, '_my_plugin_data', $data );
```

## Right

```php
<?php
$data = wp_json_encode( array( 'quote' => 'Say "hi"' ) );
update_post_meta( $post_id, '_my_plugin_data', wp_slash( $data ) );
```

## Test

Read the value back with `json_decode( get_post_meta( $post_id, '_my_plugin_data', true ), true )`. The wrong code gives `null`, and the right code gives the array.

## Applies to

`add_post_meta()`, `update_post_meta()` and the other metadata functions, `wp_insert_post()` and `wp_update_post()`. `wp_slash()` works on strings and arrays and leaves objects as they are. A value taken from `$_POST` that was already passed through `wp_unslash()` needs `wp_slash()` again.
