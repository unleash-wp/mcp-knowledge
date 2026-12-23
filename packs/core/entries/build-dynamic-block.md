---
slug: build-dynamic-block
title: "How to build a dynamic block with render.php"
type: guide
status: released
wordpress:
  min: "6.1"
source: "https://developer.wordpress.org/block-editor/how-to-guides/block-tutorial/creating-dynamic-blocks/"
summary: "Set render to file:./render.php in block.json and register the block with register_block_type(); render.php gets $attributes, $content and $block and must escape every value it prints."
fix: "Set render to file:./render.php in block.json, register the folder on init, print attributes with esc_html() and the wrapper with get_block_wrapper_attributes()."
aliases: ["dynamic block", "render.php", "server side render", "block render callback", "php block", "block.json render", "render_callback", "block that shows latest posts", "create a block with php output", "custom block"]
updated: 2026-12-20
---

## Why

A dynamic block saves no markup in the post. WordPress calls `render.php` each time the block is shown, so the output follows the data. The file runs inside a function, so its variables are local, but give them a prefix anyway so a copy into a template cannot clash. It provides `$attributes`, `$content` (the saved inner blocks) and `$block`. Attribute values come from the post content and can be changed by any author, so escape them when you print them. `get_block_wrapper_attributes()` returns the wrapper class and style attributes that the block supports setting, already escaped. Register the built folder on `init` with `register_block_type( __DIR__ . '/build/card' )`. A dynamic block needs no `save` function.

## Right

```php
<?php
// Plugin file: register the built folder. Its block.json, shortened:
// { "apiVersion": 3, "name": "acme/card", "title": "Card", "attributes": { "title": { "type": "string" } }, "render": "file:./render.php" }
add_action(
	'init',
	function () {
		register_block_type( __DIR__ . '/build/card' );
	}
);

// render.php in that folder:
$acme_title = isset( $attributes['title'] ) ? $attributes['title'] : '';
?>
<div <?php echo get_block_wrapper_attributes(); // phpcs:ignore WordPress.Security.EscapeOutput.OutputNotEscaped -- Escaped by core. ?>>
	<h2><?php echo esc_html( $acme_title ); ?></h2>
	<?php echo wp_kses_post( $content ); ?>
</div>
```

## Test

Insert the block, save, and view the page: the output must come from `render.php`. Set the title attribute to `<script>alert(1)</script>` in the code editor: the page must show it as text. Change the PHP and reload: the output changes without editing the post.

## Applies to

Blocks that show data that changes (queries, user, time) or need server code. A block with fixed markup needs no `render.php`. In a theme or plugin built with `wp-scripts`, keep `render.php` in the block folder so the build copies it.
