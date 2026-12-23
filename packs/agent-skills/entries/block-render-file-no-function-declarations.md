---
slug: block-render-file-no-function-declarations
title: "Function declared inside a block render file"
type: guide
status: released
wordpress:
  min: "6.1"
source: "https://developer.wordpress.org/block-editor/reference-guides/block-api/block-metadata/"
summary: "The render file of a block is loaded once for every instance on the page, so declaring a function or class in it causes a fatal redeclare error on the second instance."
fix: "Move shared functions and classes to a file loaded once, such as the plugin file, and only call them from the render file."
aliases: ["Cannot redeclare", "render.php function", "render file", "block render.php error", "second instance", "Fatal error Block"]
updated: 2026-12-20
---

## Why

The file named in the `render` field is included each time the block is rendered. With two instances of the block on a page the second include declares the same function again and PHP stops with a fatal error. It often passes a first test because the page holds only one instance. Shared logic belongs in a file that WordPress loads once. The render file stays a template that reads `$attributes`, `$content` and `$block`.

## Wrong

```php
<?php
// render.php
function acme_format_price( $value ) {
	return number_format_i18n( (float) $value, 2 );
}
?>
<p <?php echo get_block_wrapper_attributes(); ?>>
	<?php echo esc_html( acme_format_price( $attributes['price'] ) ); ?>
</p>
```

## Right

```php
<?php
// render.php, with acme_format_price() defined in the plugin's included helper file.
?>
<p <?php echo get_block_wrapper_attributes(); ?>>
	<?php echo esc_html( acme_format_price( $attributes['price'] ) ); ?>
</p>
```

## Test

Put two instances of the block in one post and open the front end: the page must render without a fatal error. Repeat in the editor preview.

## Applies to

Blocks that use the `render` field (WordPress 6.1 and later). The same applies to classes and constants declared in that file.
