---
slug: block-attribute-enum-drops-value
title: "A block attribute with an enum of post or term IDs loses every choice when one entry is deleted"
type: ai-mistake
status: released
wordpress: {}
source: "https://developer.wordpress.org/block-editor/reference-guides/block-api/block-attributes/"
summary: "When one value in an attribute is not in its enum, WordPress drops the whole attribute, so one deleted post empties a list of chosen posts."
fix: "Declare only the type for choices that can change, and leave out missing entries while rendering."
aliases: ["enum block attribute", "items enum", "block attribute reset to default", "prepare_attributes_for_render", "selected posts disappear"]
updated: 2026-12-24
---

## Why

Before a dynamic block is rendered, `WP_Block_Type::prepare_attributes_for_render()` checks each attribute against its schema. An invalid attribute is removed as a whole, and its `default` is used if it has one. An `enum` built from the posts or terms of the site changes as soon as somebody deletes one, and a block that stored three IDs then renders none, although two of them still exist. An `enum` suits a list that is fixed in the code, such as `small` and `large`.

## Wrong

```php
<?php
// my_plugin_render_related() is the same as in the right code.
register_block_type( 'my-plugin/related', array(
	'attributes'      => array(
		'ids' => array(
			'type'    => 'array',
			'default' => array(),
			'items'   => array(
				'type' => 'integer',
				'enum' => get_posts( array( 'fields' => 'ids', 'numberposts' => 200 ) ),
			),
		),
	),
	'render_callback' => 'my_plugin_render_related',
) );
```

## Right

```php
<?php
register_block_type( 'my-plugin/related', array(
	'attributes'      => array(
		'ids' => array(
			'type'    => 'array',
			'default' => array(),
			'items'   => array( 'type' => 'integer' ),
		),
	),
	'render_callback' => 'my_plugin_render_related',
) );

function my_plugin_render_related( $attributes ) {
	$items = '';
	foreach ( $attributes['ids'] as $id ) {
		if ( $id > 0 && 'post' === get_post_type( $id ) && 'publish' === get_post_status( $id ) ) {
			$items .= '<li>' . esc_html( get_the_title( $id ) ) . '</li>';
		}
	}
	return '' === $items ? '' : '<ul>' . $items . '</ul>';
}
```

## Test

Store the IDs of three published posts in the block, delete one of the posts permanently and open the page. With the `enum` the block shows nothing, and without it the block shows the two posts that are left.

## Applies to

Attributes of blocks that are rendered in PHP, at every level of the schema (`enum` and `items.enum`).
