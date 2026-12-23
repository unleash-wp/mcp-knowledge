---
slug: block-bindings-supported-attributes
title: "Block binding on an attribute that bindings do not support"
type: ai-mistake
status: released
wordpress:
  min: "6.5"
source: "https://developer.wordpress.org/block-editor/reference-guides/block-api/block-bindings/"
summary: "Block bindings only work on a short list of attributes of core blocks, such as content of a paragraph; a binding on any other attribute is skipped without a message."
fix: "Bind a listed attribute, or add the attribute with the block_bindings_supported_attributes filter (WordPress 6.9 and later)."
aliases: ["metadata.bindings", "block bindings attribute", "binding not working", "supported attributes", "block_bindings_supported_attributes", "Bindings className", "custom block bindings"]
updated: 2026-12-20
---

## Why

WordPress applies a binding only to attributes on a fixed list per block. Examples are `content` for `core/paragraph` and `core/heading`, `url`, `alt` and `caption` for `core/image`, and `url`, `text`, `linkTarget` and `rel` for `core/button`. For every other attribute, and for every block that is not on the list, the binding is skipped silently and the block keeps its saved value. Since WordPress 6.9 the filters `block_bindings_supported_attributes` and `block_bindings_supported_attributes_{$block_type}` add attributes, for example for a custom block. The list also decides which attributes Pattern Overrides can change.

## Wrong

```html
<!-- wp:paragraph {"metadata":{"bindings":{"className":{"source":"core/post-meta","args":{"key":"acme_class"}}}}} -->
<p>Text</p>
<!-- /wp:paragraph -->
```

## Right

```html
<!-- wp:paragraph {"metadata":{"bindings":{"content":{"source":"core/post-meta","args":{"key":"acme_subtitle"}}}}} -->
<p></p>
<!-- /wp:paragraph -->
```

## Test

Render a post that holds the block and compare the output with the source value. If the value is missing, read the list of supported attributes for the block, or call `get_block_bindings_supported_attributes( 'core/paragraph' )` in WordPress 6.9 or later.

## Applies to

Markup, patterns and templates that use `metadata.bindings`, and plugins that bind their own blocks.
