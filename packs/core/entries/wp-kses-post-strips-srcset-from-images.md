---
slug: wp-kses-post-strips-srcset-from-images
title: "wp_kses_post() removes srcset, sizes and decoding from the image that WordPress printed"
type: ai-mistake
status: released
wordpress: {}
topic: php
source: "https://developer.wordpress.org/reference/functions/wp_kses_post/"
summary: "Passing the result of wp_get_attachment_image() through wp_kses_post() removes srcset and sizes, so a phone loads the large file."
fix: "Print the HTML of wp_get_attachment_image() directly, because the function escapes its own attributes."
aliases: ["srcset missing", "sizes attribute removed", "wp_get_attachment_image escape", "responsive images lost", "decoding async removed", "kses img attributes"]
updated: 2026-12-24
---

## Why

The list of tags and attributes that `wp_kses_post()` allows has no `srcset`, `sizes` or `decoding` for `img`. The picture still appears, so the loss is easy to miss, but the browser can no longer choose a smaller file. `wp_get_attachment_image()` builds the tag itself and runs every attribute through `esc_attr()`. A coding standard may ask for escaping at this place, and the answer is a short comment for that rule, not a second filter that removes attributes.

## Wrong

```php
<?php
echo wp_kses_post( wp_get_attachment_image( $image_id, 'large' ) );
```

## Right

```php
<?php
// The function escapes every attribute it prints.
echo wp_get_attachment_image( $image_id, 'large' ); // phpcs:ignore WordPress.Security.EscapeOutput.OutputNotEscaped
```

## Test

Upload a picture that is wider than 1024 pixels, print it both ways and look at the page source. Only the right code has `srcset` and `sizes` on the `img` tag.

## Applies to

HTML that comes directly from `wp_get_attachment_image()` or `get_the_post_thumbnail()`. HTML from users or from another source still needs `wp_kses_post()`.
