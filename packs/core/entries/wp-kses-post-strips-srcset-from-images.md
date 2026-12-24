---
slug: wp-kses-post-strips-srcset-from-images
title: "wp_kses_post() removes srcset, sizes and decoding from the image that WordPress printed"
type: ai-mistake
status: released
wordpress: {}
topic: php
source: "https://github.com/WordPress/wordpress-develop/blob/trunk/src/wp-includes/kses.php"
summary: "Passing the result of wp_get_attachment_image() through wp_kses_post() removes srcset and sizes, so a phone loads the large file."
fix: "Print the HTML of wp_get_attachment_image() directly, because the function escapes the attribute values itself."
aliases: ["srcset missing", "sizes attribute removed", "wp_get_attachment_image escape", "responsive images lost", "decoding async removed", "kses img attributes"]
signals:
  - match: '\bwp_kses_post\s*\(\s*(?:wp_get_attachment_image|get_the_post_thumbnail)\s*\('
    class: context
    language: php
    stripStrings: true
    condition: "Is the img list of wp_kses_post() left without srcset and sizes, because no wp_kses_allowed_html filter adds them?"
updated: 2026-12-24
---

## Why

The list of tags and attributes that `wp_kses_post()` allows has no `srcset`, `sizes` or `decoding` for `img`. The picture still appears, so the loss is easy to miss, but the browser can no longer choose a smaller file. `wp_get_attachment_image()` builds the tag itself and runs every attribute value through `esc_attr()`, and the WordPress Coding Standards know it as a function that escapes its own output, so no second filter is needed.

## Wrong

```php
<?php
echo wp_kses_post( wp_get_attachment_image( $image_id, 'large' ) );
```

## Right

```php
<?php
echo wp_get_attachment_image( $image_id, 'large' );
```

## Test

Upload a picture that is wider than 1024 pixels, print it both ways and look at the page source. Only the right code has `srcset` and `sizes` on the `img` tag.

## Applies to

HTML that comes directly from `wp_get_attachment_image()` or `get_the_post_thumbnail()`. Keep the names of the attributes in the `$attr` argument fixed in your code. HTML from users or from another source still needs `wp_kses_post()`.
