---
slug: pattern-image-alt-in-img-tag
title: "Image alt text in a pattern written only into the block comment"
type: ai-mistake
status: released
wordpress:
  min: "6.0"
source: "https://developer.wordpress.org/block-editor/reference-guides/block-api/block-attributes/"
summary: "The Image block reads alt from the alt attribute of the img tag, not from the block comment, so alt text that only sits in the comment JSON never reaches the page."
fix: "Write the alt text into the img tag; use alt=\"\" only for decorative images."
aliases: ["alt text pattern", "wp:image alt", "image description", "screen reader image", "empty alt", "decorative image"]
signals:
  - match: '<!--\s*wp:image\s*\{[^}]{0,300}"alt"\s*:'
    class: context
    language: php
    condition: "Is the alt text missing from the alt attribute of the img tag below the comment?"
updated: 2026-12-21
---

## Why

In `block.json` the Image block declares `alt` with `"source": "attribute"`, `"selector": "img"`. An attribute with a source is read from the saved HTML. Only attributes without a source live in the comment delimiter. An `"alt"` key in the `wp:image` block comment is therefore ignored, and the image keeps whatever the img tag says, often an empty string. A screen reader then skips an image that carries information, or reads the file name.

Decide per image. An image that carries information, such as a team photo next to "Meet the team" or a chart, needs a short description of what it shows. An image that is only decoration, such as a background texture or a divider, gets an empty `alt=""`, so assistive technology skips it. Never leave the attribute out: then some screen readers read the file name. In a pattern file, wrap the text in a translation function and `esc_attr`.

## Wrong

```html
<!-- wp:image {"alt":"Our team at the spring meetup"} -->
<figure class="wp-block-image"><img src="team.webp" alt=""/></figure>
<!-- /wp:image -->
```

## Right

```html
<!-- wp:image -->
<figure class="wp-block-image"><img src="<?php echo esc_url( get_theme_file_uri( 'assets/images/team.webp' ) ); ?>" alt="<?php esc_attr_e( 'Our team at the spring meetup', 'acme-theme' ); ?>"/></figure>
<!-- /wp:image -->
```

## Test

Insert the pattern, select the image and open the block settings: the Alternative text field must show the description. On the front end, inspect the img tag and check the alt attribute. For a decorative image the attribute must be present and empty.

## Applies to

Image blocks in pattern files, templates and generated block markup. The same rule holds for other attributes with a source, such as the image `url` and `title` and the button `url`.
