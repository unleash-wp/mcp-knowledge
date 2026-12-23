---
slug: ability-output-failure-after-write
title: "Ability output that fails its own output_schema"
type: guide
status: released
wordpress:
  min: "6.9"
source: "https://github.com/WordPress/wordpress-develop/blob/6a222c3a55efc98072b6acfed96ddabc0eb531d1/src/wp-includes/abilities-api/class-wp-ability.php"
summary: "execute() validates the result against output_schema after the callback ran, so a result that does not match returns an error although a write may already be saved."
fix: "Make output_schema describe every value the callback can return, including null for values that may be unavailable."
aliases: ["output_schema", "ability_invalid_output", "output validation", "nullable field", "invalid result"]
updated: 2026-12-20
---

## Why

Output validation is the last step of `WP_Ability::execute()`. The callback has finished, so an order is already created or a record already changed when the caller receives `ability_invalid_output` (named `ability_output_schema_mismatch` in the development version). A caller that retries then writes twice. The usual cause is a schema that is too narrow: a field typed `string` that is sometimes null, or a required key that one branch of the callback leaves out.

## Wrong

```php
<?php
'output_schema' => array(
	'type'       => 'object',
	'properties' => array(
		'order_id'    => array( 'type' => 'integer' ),
		'receipt_url' => array( 'type' => 'string' ),
	),
	'required'   => array( 'order_id', 'receipt_url' ),
),
```

## Right

```php
<?php
'output_schema' => array(
	'type'       => 'object',
	'properties' => array(
		'order_id'    => array( 'type' => 'integer' ),
		'receipt_url' => array( 'type' => array( 'string', 'null' ) ),
	),
	'required'   => array( 'order_id', 'receipt_url' ),
),
```

## Test

Run the ability for a case where the receipt is not ready yet and expect the result with `receipt_url` set to null. Exercise every branch of the callback, including empty results, and compare each return value with the schema.

## Applies to

Abilities with an `output_schema`, most of all those that write. Say in the field description what null means.
