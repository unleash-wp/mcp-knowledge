---
slug: shortcode-attribute-printed-unescaped
title: "Shortcode attribute printed without escaping"
type: security
status: released
wordpress:
  min: "2.8"
source: "https://developer.wordpress.org/plugins/shortcodes/shortcodes-with-parameters/"
summary: "shortcode_atts() only fills defaults, it does not clean values. A shortcode attribute written by a contributor and printed as it is can break out of an HTML attribute and add its own script for every visitor."
fix: "Escape each attribute value for the place where you print it: esc_attr(), esc_html() or esc_url()."
aliases: ["shortcode_atts", "shortcode attributes", "stored XSS shortcode", "add_shortcode escaping", "block attributes escape", "contributor XSS", "render_callback attributes", "escape output", "output safely", "xss", "user input in html"]
signals:
  - match: '\.\s*\$atts\s*\[\s*[''"]\w+[''"]\s*\]'
    class: context
    language: php
    unless: '\bwp_kses\w*\s*\('
    unlessIn: function
    condition: "Is the attribute placed in the markup without a function that escapes it?"
  - match: 'add_shortcode\s*\([^;]{0,200}?\bfunction\s*\([^)]{0,60}\)[\s\S]{0,400}?\.\s*\$(?:a|atts|attr|attrs|attributes|args|params)\s*\[\s*[\''"]\w+[\''"]\s*\]'
    class: context
    language: php
    condition: "Is the attribute placed in the markup without a function that escapes it?"
    unless: '\bwp_kses\w*\s*\('
    unlessIn: function
contributors: ["WordPress Security Skills by Rizvi (MIT)"]
updated: 2026-12-20
---

## Why

Users with the contributor role can write shortcodes in a post, and the value of an attribute is theirs. When the post is saved, WordPress removes tags a contributor may not use, but a quote character in an attribute value is not a tag, so a value such as `x" onmouseover="...` stays. A callback that prints it inside `class="..."` lets that value close the attribute and add its own. `shortcode_atts()` merges your defaults with the given attributes and drops unknown keys. It does not sanitize anything. The same holds for the `$attributes` array of a dynamic block.

## Wrong

```php
<?php
add_shortcode( 'acme_box', 'acme_box_shortcode' );

function acme_box_shortcode( $atts ) {
	$atts = shortcode_atts( array( 'class' => '' ), $atts, 'acme_box' );
	return '<div class="' . $atts['class'] . '">' . esc_html__( 'Box', 'acme' ) . '</div>';
}
```

## Right

```php
<?php
add_shortcode( 'acme_box', 'acme_box_shortcode' );

function acme_box_shortcode( $atts ) {
	$atts = shortcode_atts( array( 'class' => '' ), $atts, 'acme_box' );
	return '<div class="' . esc_attr( $atts['class'] ) . '">' . esc_html__( 'Box', 'acme' ) . '</div>';
}
```

## Test

Save a post with `[acme_box class='a"b']` and view the page source. In the wrong version the class attribute ends after `a`. In the right version the quote appears as `&quot;` inside the value.

## Applies to

Shortcode callbacks and the `render_callback` of dynamic blocks. Choose the escaper by the target: `esc_attr()` in attributes, `esc_url()` in `href` and `src`, `esc_html()` in text. A shortcode callback must return its markup, not echo it.
