---
slug: ability-input-additional-properties
title: "Ability input schema that accepts misspelled keys"
type: guide
status: released
wordpress:
  min: "6.9"
source: "https://developer.wordpress.org/rest-api/extending-the-rest-api/schema/"
summary: "An object schema without additionalProperties set to false accepts unknown keys, so a misspelled filter is ignored and the ability answers with a broader result than the caller asked for."
fix: "Set 'additionalProperties' => false on every object in input_schema, including nested objects."
aliases: ["additionalProperties", "strict schema", "parameter typo", "unknown property", "input_schema strict"]
updated: 2026-12-20
---

## Why

WordPress validates objects against the JSON Schema subset in `rest_validate_value_from_schema()`. Unknown keys pass unless `additionalProperties` is `false`. A caller that sends `par_page` instead of `per_page`, or `stauts` instead of `status`, gets no error; the filter is dropped and the call returns or changes more than intended. For write abilities that is the difference between updating one record and updating all. Start strict and loosen only when a real use case needs more.

## Wrong

```php
<?php
'input_schema' => array(
	'type'       => 'object',
	'properties' => array(
		'status'   => array( 'type' => 'string', 'enum' => array( 'draft', 'publish' ) ),
		'per_page' => array( 'type' => 'integer', 'minimum' => 1, 'maximum' => 100 ),
	),
),
```

## Right

```php
<?php
'input_schema' => array(
	'type'                 => 'object',
	'additionalProperties' => false,
	'properties'           => array(
		'status'   => array( 'type' => 'string', 'enum' => array( 'draft', 'publish' ) ),
		'per_page' => array( 'type' => 'integer', 'minimum' => 1, 'maximum' => 100 ),
	),
),
```

## Test

Run the ability with `array( 'par_page' => 5 )` and expect a `WP_Error` with the code `ability_invalid_input`. Run it with `array( 'per_page' => 5 )` and expect a result.

## Applies to

Input schemas of abilities, and any REST argument or schema with the object type. Free-form metadata objects may keep `additionalProperties` open when the reason is documented.
