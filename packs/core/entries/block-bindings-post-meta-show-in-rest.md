---
slug: block-bindings-post-meta-show-in-rest
title: "Post meta bound to a block but not registered for REST"
type: ai-mistake
status: released
wordpress:
  min: "6.5"
source: "https://developer.wordpress.org/block-editor/reference-guides/block-api/block-bindings/"
summary: "The core/post-meta binding only returns meta that is registered with show_in_rest and whose key does not start with an underscore; any other key leaves the block empty."
fix: "Register the field with register_post_meta() and show_in_rest set to true, and use a key without a leading underscore."
aliases: ["core/post-meta", "post meta binding", "block bindings empty", "meta field block", "show_in_rest", "register_post_meta", "binding shows nothing"]
signals:
  - match: '\bregister_(?:post_meta\s*\(|meta\s*\(\s*[''"]post[''"])'
    class: context
    language: php
    condition: "the field is shown through a core/post-meta binding or edited in the block editor"
    unless: '\bshow_in_rest\b'
    unlessIn: call
updated: 2026-12-20
---

## Why

For `core/post-meta` WordPress returns a value only when the meta key is registered for the post type with `show_in_rest`, and the key is not protected. Keys that start with an underscore are protected. If either rule fails the source returns `null` and the block keeps its saved content, so the page shows nothing and gives no error. The check also hides the value of a post that visitors cannot read: a private post or one behind a password returns nothing to people without access. The same registration lets the editor load and save the field over REST.

## Wrong

```php
<?php
if ( ! defined( 'ABSPATH' ) ) {
	exit;
}

add_action( 'init', function () {
	register_post_meta(
		'post',
		'_acme_subtitle',
		array(
			'single' => true,
			'type'   => 'string',
		)
	);
} );
```

## Right

```php
<?php
if ( ! defined( 'ABSPATH' ) ) {
	exit;
}

add_action( 'init', function () {
	register_post_meta(
		'post',
		'acme_subtitle',
		array(
			'single'            => true,
			'type'              => 'string',
			'show_in_rest'      => true,
			'sanitize_callback' => 'sanitize_text_field',
		)
	);
} );
```

## Test

Save a value in the field, bind a paragraph to it with `"source":"core/post-meta"` and `"args":{"key":"acme_subtitle"}`, and view the post. The text must appear on the front end and in the editor. Then log out and open a private post: it must not show the value.

## Applies to

Blocks bound to post meta in WordPress 6.5 or later. Meta read by your own binding source follows your own callback, so check access there yourself.
