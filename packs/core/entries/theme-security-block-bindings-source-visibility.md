---
slug: theme-security-block-bindings-source-visibility
title: "Custom block bindings source that returns data without checking who may see it"
type: ai-mistake
status: released
wordpress:
  min: "6.5"
source: "https://developer.wordpress.org/block-editor/reference-guides/block-api/block-bindings/"
summary: "The core/post-meta source returns nothing for protected meta, unregistered meta and posts the visitor cannot see. A custom source gets the same request and must make the same checks, or it prints private data on a public page."
fix: "In get_value_callback allow only a fixed list of keys, and check is_post_publicly_viewable() or current_user_can( read_post ) and post_password_required() before returning a value."
aliases: ["register_block_bindings_source", "get_value_callback", "block bindings private meta", "custom binding source", "bindings user email", "bindings show private data", "core/post-meta", "block bindings security"]
updated: 2026-12-20
---

## Why

A binding source turns a block attribute into a value that is looked up on the server each time the block renders, for every visitor. Core's own post meta source refuses when the post is not publicly viewable and the user cannot read it, when the post needs a password, when the key is protected (it starts with an underscore) and when the meta is not registered with `show_in_rest`. A custom source that calls `get_post_meta()` or `get_user_meta()` with a key from the block attribute skips all of that, so a block in a public template can print an email address, an order note or a draft's field. A custom source cannot rely on `show_in_rest`, so it should name the keys it serves in code: anyone who can edit a block can write any key into the binding arguments. Do not make private meta public with `show_in_rest` just to make a binding work: that also exposes it in the REST API.

## Wrong

```php
<?php
add_action( 'init', function () {
	register_block_bindings_source( 'acme/field', array(
		'label'              => __( 'Acme field', 'acme' ),
		'uses_context'       => array( 'postId' ),
		'get_value_callback' => function ( $args, $block ) {
			return get_post_meta( $block->context['postId'], $args['key'], true );
		},
	) );
} );
```

## Right

```php
<?php
add_action( 'init', function () {
	register_block_bindings_source( 'acme/field', array(
		'label'              => __( 'Acme field', 'acme' ),
		'uses_context'       => array( 'postId' ),
		'get_value_callback' => function ( $args, $block ) {
			$post_id = (int) ( $block->context['postId'] ?? 0 );
			$key     = $args['key'] ?? '';
			// Only these keys are ever served, whatever the block arguments say.
			$allowed = array( 'acme_subtitle', 'acme_byline' );
			if ( ! $post_id || ! is_string( $key ) || ! in_array( $key, $allowed, true ) ) {
				return null;
			}
			if ( ! is_post_publicly_viewable( $post_id ) && ! current_user_can( 'read_post', $post_id ) ) {
				return null;
			}
			if ( post_password_required( $post_id ) ) {
				return null;
			}
			return get_post_meta( $post_id, $key, true );
		},
	) );
} );
```

## Test

Bind a paragraph to `_edit_lock` or to the field of a draft post and view the page logged out. The wrong version prints the value. The right version shows no value, and a key that is not in the list never prints.

## Applies to

`register_block_bindings_source()` in themes and plugins (6.5 and later). Returning `null` keeps the content saved in the block as a fallback; return an empty string to print nothing.
