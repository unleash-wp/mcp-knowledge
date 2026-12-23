---
slug: block-bindings-source-registration
title: "Block bindings source registered with a bad name or without required arguments"
type: ai-mistake
status: released
wordpress:
  min: "6.5"
source: "https://developer.wordpress.org/reference/functions/register_block_bindings_source/"
summary: "register_block_bindings_source() refuses a name without a lowercase namespace prefix and arguments without a label and a callable get_value_callback; the source is then not registered."
fix: "Use a name like acme/subtitle, pass label and get_value_callback, and register on the init hook."
aliases: ["register_block_bindings_source", "block bindings source", "custom binding source", "get_value_callback", "register bindings source"]
signals:
  - match: 'register_block_bindings_source\s*\(\s*[''"](?![a-z0-9-]+/(?:[a-z0-9-]*[''"]|[a-z0-9-]*\{))'
    class: context
    language: php
    condition: "the first argument is a literal source name"
updated: 2026-12-20
---

## Why

A source name needs a namespace and a slug, both made of lowercase letters, digits and dashes, such as `acme/subtitle`. `label` and a callable `get_value_callback` are required, and `uses_context` must be an array when it is given. If any rule fails, WordPress calls `_doing_it_wrong()` and returns `false`. A block that points at the missing source is not changed: the binding is skipped and the block shows its saved content. The only sign is the notice in the log. The registration must run on `init`. The callback runs for every visitor, so it must also check who may see the value; see the entry on binding sources that return data without a visibility check.

## Wrong

```php
<?php
if ( ! defined( 'ABSPATH' ) ) {
	exit;
}

add_action( 'init', function () {
	register_block_bindings_source(
		'AcmeSubtitle',
		array(
			'get_value_callback' => 'acme_subtitle_value',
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
	register_block_bindings_source(
		'acme/subtitle',
		array(
			'label'              => __( 'Subtitle', 'acme' ),
			'get_value_callback' => 'acme_subtitle_value',
			'uses_context'       => array( 'postId' ),
		)
	);
} );

function acme_subtitle_value( array $source_args, WP_Block $block_instance ) {
	$post_id = (int) ( $block_instance->context['postId'] ?? 0 );
	if ( ! $post_id || post_password_required( $post_id ) ) {
		return null;
	}
	if ( ! is_post_publicly_viewable( $post_id ) && ! current_user_can( 'read_post', $post_id ) ) {
		return null;
	}
	return get_post_meta( $post_id, 'acme_subtitle', true );
}
```

## Test

Turn on `WP_DEBUG` and `WP_DEBUG_LOG`, load a page and read the log: there must be no "Block bindings source" notice. Check that `get_block_bindings_source( 'acme/subtitle' )` returns an object, then view a block bound to it on the front end.

## Applies to

Plugins and themes that add their own block bindings source. Sources that ship with WordPress, such as `core/post-meta`, are registered the same way.
