---
slug: interactivity-context-attribute-escaping
title: "data-wp-context printed from json_encode"
type: security
status: released
wordpress:
  min: "6.5"
source: "https://developer.wordpress.org/reference/functions/wp_interactivity_data_wp_context/"
summary: "Build a data-wp-context attribute with wp_interactivity_data_wp_context(), because plain JSON in a single quoted attribute lets an apostrophe in the data end the attribute."
fix: "Echo wp_interactivity_data_wp_context( $context ) instead of printing encoded JSON by hand."
aliases: ["data-wp-context", "JSON attribute", "XSS Interactivity", "json_encode attribute", "wp_json_encode attribute", "escape context"]
updated: 2026-12-20
---

## Why

The context holds data that often comes from posts, users or options. `json_encode()` and `wp_json_encode()` escape the double quote, but not the apostrophe, so a value such as `x' onmouseover='alert(1)` closes a single quoted attribute and adds an event handler. Printing it through `esc_attr()` is safer but easy to forget. The helper `wp_interactivity_data_wp_context()` encodes with the options that turn tags, apostrophes, quotes and ampersands into escape sequences and returns the whole attribute, with the namespace if you pass one.

## Wrong

```php
<div data-wp-context='<?php echo wp_json_encode( $context ); ?>'>
	<?php echo esc_html( $title ); ?>
</div>
```

## Right

```php
<div <?php echo wp_interactivity_data_wp_context( $context, 'acme' ); ?>>
	<?php echo esc_html( $title ); ?>
</div>
```

## Test

Put a value with an apostrophe and an angle bracket, such as `x' onmouseover='alert(1)<b>`, into the context. View the page source: the attribute must hold the escaped sequences, and no new attribute may appear on the element.

## Applies to

Every server rendered use of `data-wp-context`, in blocks, themes and plugins. The helper has existed since WordPress 6.5.
