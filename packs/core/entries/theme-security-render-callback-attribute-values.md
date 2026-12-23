---
slug: theme-security-render-callback-attribute-values
title: "Dynamic block that puts an attribute into a tag name or class without checking the value"
type: ai-mistake
status: released
wordpress:
  min: "5.0"
source: "https://developer.wordpress.org/block-editor/reference-guides/block-api/block-attributes/"
summary: "WordPress checks a declared block attribute against its schema type, but not against your intent. A tag name, a class or a number taken from an attribute must be checked against a list or a range before it is used."
fix: "Allow only known values: in_array() with strict true for names, min() and max() around an integer, sanitize_html_class() for a class token."
aliases: ["dynamic block attributes", "render_callback attributes", "tag name from attribute", "heading level attribute", "block attribute enum", "sanitize_html_class", "block attribute validation", "level attribute", "tagName attribute"]
updated: 2026-12-20
---

## Why

`prepare_attributes_for_render()` checks each declared attribute against the type and the other keywords of its schema and drops a value that fails. That helps, but it is not a guarantee for your code. An attribute without `enum` accepts any string, a `type: string` attribute can hold `h1 onclick=x`, and an attribute that block.json does not declare is passed on as it is. A value that becomes part of a tag name, a class list or an inline style is parsed by the browser as markup, so escaping with `esc_attr()` is not enough for the tag name: the name must be one of a known few. List the allowed values in code even when block.json has an `enum`: a block type without declared attributes is not checked at all, an attribute that is not declared is passed on, and your function may be called with values that did not come through that check.

## Wrong

```php
<?php
function acme_render_title( $attributes ) {
	$tag = $attributes['tagName'] ?? 'h2';
	return "<{$tag} class=\"acme-title\">" . esc_html( $attributes['text'] ?? '' ) . "</{$tag}>";
}
```

## Right

```php
<?php
function acme_render_title( $attributes ) {
	$tag = $attributes['tagName'] ?? 'h2';
	if ( ! in_array( $tag, array( 'h1', 'h2', 'h3', 'h4', 'h5', 'h6' ), true ) ) {
		$tag = 'h2';
	}
	return sprintf( '<%1$s class="acme-title">%2$s</%1$s>', $tag, esc_html( $attributes['text'] ?? '' ) );
}
```

## Test

Edit the saved content so the block comment holds `"tagName":"script"` and view the page. The wrong version prints a script tag. The right version prints an `h2`.

## Applies to

The `render_callback` or `render.php` of dynamic blocks, and PHP that builds a tag or a class from any saved value. Integer attributes: cast with `(int)` and clamp with `min()` and `max()`.
