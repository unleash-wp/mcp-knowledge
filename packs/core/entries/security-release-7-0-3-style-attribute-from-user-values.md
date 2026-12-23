---
slug: security-release-7-0-3-style-attribute-from-user-values
title: "A style attribute or custom CSS built from user values"
type: ai-mistake
status: released
wordpress: {}
source: "https://wordpress.org/news/2026/08/wordpress-7-0-3-release/"
summary: "Release 7.0.3 closed a bypass of the safe CSS attribute filter that let an author inject CSS. Writing a user value into a style attribute with string joining is the same risk in your own code: validate the value with a strict check, then filter and escape."
fix: "Validate colours with sanitize_hex_color() or a list, pass free form CSS through safecss_filter_attr(), then esc_attr() the whole style value."
aliases: ["safecss_filter_attr", "style attribute from attribute", "css injection", "sanitize_hex_color", "inline style user value", "safe_style_css", "block style attribute php", "css injection wordpress", "user color in style"]
updated: 2026-12-20
---

## Why

CSS is not harmless text. A value in `style=""` can hide or move parts of the page, load an image from another host, and on some browsers or pages reach script through older features. WordPress filters inline styles that come from post content with `safecss_filter_attr()`, which keeps only the properties on the `safe_style_css` list and removes URLs with other protocols, and release 7.0.3 fixed a way around that filter. Rely on a strict check where you can: a colour from a block attribute is `sanitize_hex_color()` or a value from a short list. Where free form CSS is needed, pass it through `safecss_filter_attr()` and then through `esc_attr()` for the attribute. Do not print a user value into a `style` element at all.

## Wrong

```php
<?php
function acme_render_box( $attributes ) {
	$bg = $attributes['background'] ?? '';
	return '<div style="background:' . $bg . '">' . esc_html__( 'Box', 'acme' ) . '</div>';
}
```

## Right

```php
<?php
function acme_render_box( $attributes ) {
	$bg    = sanitize_hex_color( $attributes['background'] ?? '' );
	$style = $bg ? safecss_filter_attr( 'background:' . $bg ) : '';
	return '<div style="' . esc_attr( $style ) . '">' . esc_html__( 'Box', 'acme' ) . '</div>';
}
```

## Test

Save the attribute as `red;position:fixed;inset:0`. The wrong version prints all of it. The right version prints no style, because the value is not a hex colour.

## Applies to

Dynamic blocks, shortcodes and widgets that print a style attribute from stored values. For colours that must allow names or functions, use a list of allowed values in code.
