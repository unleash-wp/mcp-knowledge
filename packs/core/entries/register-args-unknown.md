---
slug: register-args-unknown
title: "Argument that register_post_type(), register_taxonomy() or register_block_type() does not read"
type: ai-mistake
topic: plugin-basics
status: released
wordpress:
  min: "5.0"
source: "https://developer.wordpress.org/reference/functions/register_post_type/"
summary: "WordPress ignores an argument it does not know and shows no notice, so a made-up name such as show_in_gutenberg or a block.json name such as renderCallback in PHP has no effect."
fix: "Use the documented name: show_in_rest for the block editor, public for visibility, and render_callback or editor_script_handles (WordPress 6.1 and newer) for a block registered in PHP."
aliases: ["show_in_gutenberg", "is_public", "renderCallback", "editorScript in PHP", "register_post_type args", "register_block_type args", "block not rendering", "post type not in block editor"]
updated: 2026-12-25
---

## Why

The registration functions take an array of settings. A key that WordPress does not know is kept or dropped without any message, so the code looks right and does nothing. `show_in_rest` is what makes a post type usable in the block editor. The names in `block.json` are written in camel case, but the arguments of `register_block_type()` in PHP use underscores: `renderCallback` does nothing there, `render_callback` does. A plugin may read keys of its own from these arrays, so an unknown key is only a mistake when nothing reads it.

## Wrong

```php
<?php
add_action( 'init', 'acme_register_book' );

function acme_register_book() {
	register_post_type( 'acme_book', array(
		'is_public'         => true,
		'show_in_gutenberg' => true,
	) );
}
```

## Right

```php
<?php
add_action( 'init', 'acme_register_book' );

function acme_register_book() {
	register_post_type( 'acme_book', array(
		'public'       => true,
		'show_in_rest' => true,
	) );
}
```

## Test

Register the post type and open Add New. The block editor must load, and the post type must show in the menu. For a block, open the front end and check that the output of the PHP function is there.

## Applies to

Calls of `register_post_type()`, `register_taxonomy()` and `register_block_type()` with an array written in place. Keys that another plugin documents, such as the GraphQL ones, are not meant.
