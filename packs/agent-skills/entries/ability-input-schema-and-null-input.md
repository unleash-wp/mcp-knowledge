---
slug: ability-input-schema-and-null-input
title: "Ability input without a schema or without a root default"
type: guide
status: released
wordpress:
  min: "6.9"
source: "https://github.com/WordPress/wordpress-develop/blob/6a222c3a55efc98072b6acfed96ddabc0eb531d1/src/wp-includes/abilities-api/class-wp-ability.php"
summary: "Callbacks receive input only when input_schema is set, input given without a schema is rejected, and a call without input fails against an object schema unless the schema root has a default."
fix: "Declare input_schema for every ability that takes input, and add 'default' => array() at the root when all properties are optional."
aliases: ["input_schema", "ability_missing_input_schema", "ability_invalid_input", "ArgumentCountError", "schema default value", "execute without argument"]
updated: 2026-12-20
---

## Why

`invoke_callback()` passes the input only when the schema is not empty, so a callback with a parameter but no schema gets an `ArgumentCountError`, which since WordPress 7.1 is returned as `ability_callback_exception`. Input handed to an ability without a schema is rejected with `ability_missing_input_schema`. Calling `$ability->execute()` without arguments passes null, and null is not an object: up to WordPress 7.2 the validator answers `ability_invalid_input` even when every property is optional. A `default` at the schema root is applied to null input before validation.

## Wrong

```php
<?php
'input_schema' => array(
	'type'       => 'object',
	'properties' => array(
		'per_page' => array( 'type' => 'integer', 'default' => 10 ),
	),
),
```

## Right

```php
<?php
'input_schema' => array(
	'type'       => 'object',
	'default'    => array(),
	'properties' => array(
		'per_page' => array( 'type' => 'integer', 'default' => 10 ),
	),
),
```

## Test

Run `wp_get_ability( 'acme/list-books' )->execute()` without arguments and with `array( 'per_page' => 5 )`. Both must return data, not an `ability_invalid_input` error.

## Applies to

Abilities whose input is optional. The development version for WordPress 7.3 turns null into an empty array for object schemas, so the root default is only needed for older versions.
