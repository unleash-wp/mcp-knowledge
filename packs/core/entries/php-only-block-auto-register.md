---
slug: php-only-block-auto-register
title: "PHP-only blocks: register_block_type with supports.autoRegister"
type: change
status: released
wordpress:
  min: "7.0"
source: "https://make.wordpress.org/core/2026/03/03/php-only-block-registration/"
summary: "Since WordPress 7.0 a block registered in PHP with supports.autoRegister set to true and a render_callback appears in the editor without any JavaScript, and the inspector gets controls generated from its attributes."
fix: "Pass title, typed attributes with labels, a render_callback and supports.autoRegister true to register_block_type() on init; escape attribute values in the callback."
aliases: ["autoRegister", "php only block", "register block without javascript", "server side block no js", "register_block_type render_callback", "block without build step", "auto register block"]
updated: 2026-12-20
---

## Why

A block used to need JavaScript registration to show up in the editor. For a block that only renders on the server, 7.0 drops that step: `register_block_type()` with `supports.autoRegister` set to `true` and a `render_callback` exposes the block to the editor through a client-side global. The attributes are editable, and the inspector builds a control for each attribute whose type it knows. Types such as string, integer and boolean, and a string with an `enum`, get a control; an attribute with the `local` role or an unsupported type gets none. Give every attribute a `label`, since that is the control's label, and a `default`.

This is meant for simple, low-interaction blocks, not as a replacement for the JavaScript block API. The callback still prints HTML, so escape every attribute value with the function that fits the place, for example `esc_html()`; the `enum` only limits what the control offers, not what a saved or pasted block can hold.

## Right

```php
<?php
add_action(
	'init',
	function () {
		register_block_type(
			'acme/status',
			array(
				'title'           => __( 'Status', 'acme' ),
				'attributes'      => array(
					'text' => array(
						'label'   => __( 'Text', 'acme' ),
						'type'    => 'string',
						'default' => 'All good',
					),
					'size' => array(
						'label'   => __( 'Size', 'acme' ),
						'type'    => 'string',
						'enum'    => array( 'small', 'large' ),
						'default' => 'small',
					),
				),
				'render_callback' => function ( $attributes ) {
					return '<p class="acme-status is-' . esc_attr( $attributes['size'] ) . '">' . esc_html( $attributes['text'] ) . '</p>';
				},
				'supports'        => array( 'autoRegister' => true ),
			)
		);
	}
);
```

## Test

On 7.0 open the editor and search for Status in the inserter: the block is listed without any script. Select it and check that the sidebar shows a Text field and a Size select, and that changing them updates the preview.

## Applies to

Plugins that need a small server-rendered block on WordPress 7.0 and later. Older versions do not know the flag.
