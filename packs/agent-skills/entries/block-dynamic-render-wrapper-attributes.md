---
slug: block-dynamic-render-wrapper-attributes
title: "Dynamic block output without block wrapper attributes"
type: guide
status: released
wordpress:
  min: "5.6"
source: "https://developer.wordpress.org/reference/functions/get_block_wrapper_attributes/"
summary: "Print get_block_wrapper_attributes() in the root element of a server rendered block so supports such as colors, spacing, alignment and the generated class are applied."
fix: "Add get_block_wrapper_attributes() to the opening tag of the root element."
aliases: ["get_block_wrapper_attributes", "render.php Wrapper", "Block Supports PHP", "render_callback class", "missing wp-block class", "dynamic block"]
updated: 2026-12-20
---

## Why

Block supports such as color, typography, spacing and alignment add classes and inline styles to the block wrapper. In a static block `useBlockProps.save()` writes them. A server rendered block has to ask for them itself: `get_block_wrapper_attributes()` returns the escaped attribute string for the block currently rendered, including the `wp-block-...` class. A hand-written wrapper loses every setting the editor shows in the sidebar, so the controls seem to do nothing. Values passed in the optional array are escaped by the function, so they must not be escaped first.

## Wrong

```php
<div class="acme-notice">
	<?php echo esc_html( $attributes['label'] ); ?>
</div>
```

## Right

```php
<div <?php echo get_block_wrapper_attributes( array( 'class' => 'acme-notice' ) ); ?>>
	<?php echo esc_html( $attributes['label'] ); ?>
</div>
```

## Test

Turn on a support such as background color for the block, save, and open the front end: the root element must carry the matching class and the block class. Check that the extra class is present once.

## Applies to

Blocks that use `render` in block.json or a `render_callback`. Set `supports` in block.json for the features the block should offer.
