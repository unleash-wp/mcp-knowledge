---
slug: ability-annotations-set-explicitly
title: "Ability without readonly, destructive and idempotent annotations"
type: guide
status: released
wordpress:
  min: "6.9"
source: "https://github.com/WordPress/wordpress-develop/blob/6a222c3a55efc98072b6acfed96ddabc0eb531d1/src/wp-includes/abilities-api/class-wp-ability.php"
summary: "The annotations readonly, destructive and idempotent default to null, which tells clients nothing; set all three on every ability so tools can judge its safety without running it."
fix: "Set meta.annotations with readonly, destructive and idempotent as booleans that match what the callback does."
aliases: ["ability annotations", "readonly", "destructive", "idempotent", "meta annotations", "ability hints"]
updated: 2026-12-20
---

## Why

Agents, command palettes and review tools read the annotations before they call an ability. Left at `null` they mean "unknown", so a client must treat a plain read like a delete. Core does not enforce the values; they are hints, which is why they have to be right. `readonly: true` means nothing is changed. `destructive: false` means the ability only adds and never overwrites or removes. `idempotent: true` means a repeated call with the same input changes nothing more.

## Wrong

```php
<?php
wp_register_ability( 'acme/create-note', array(
	'label'               => __( 'Create note', 'acme' ),
	'description'         => __( 'Creates a draft note.', 'acme' ),
	'category'            => 'acme',
	'execute_callback'    => 'acme_create_note',
	'permission_callback' => 'acme_can_edit_notes',
) );
```

## Right

```php
<?php
wp_register_ability( 'acme/create-note', array(
	'label'               => __( 'Create note', 'acme' ),
	'description'         => __( 'Creates a draft note.', 'acme' ),
	'category'            => 'acme',
	'execute_callback'    => 'acme_create_note',
	'permission_callback' => 'acme_can_edit_notes',
	'meta'                => array(
		'annotations' => array(
			'readonly'    => false,
			'destructive' => false,
			'idempotent'  => false,
		),
	),
) );
```

## Test

Read `$ability->get_meta_item( 'annotations' )` and expect three booleans. Compare each with the callback: any write contradicts `readonly: true`, any overwrite or delete contradicts `destructive: false`.

## Applies to

All abilities on WordPress 6.9 and later. The development version for WordPress 7.3 adds an optional `open_world` hint for abilities that reach systems outside the site. The examples use the category acme, which must be registered first, see ability-register-on-api-hooks.
