---
slug: ability-output-empty-object-json
title: "Ability result encodes an empty object as [] unless prepared with the output schema"
type: change
status: released
wordpress:
  min: "7.2"
source: "https://make.wordpress.org/core/2026/11/19/abilities-api-updates-in-wordpress-7-2/"
summary: "A PHP empty array encodes as [] even where the schema says object; 7.2 adds wp_prepare_json_value_for_client() and makes wp_prepare_json_schema_for_client() keep {} for object defaults, and the Abilities REST API uses them."
fix: "Declare type object or array in output_schema, and in a custom transport pass the result through wp_prepare_json_value_for_client() with the output schema before encoding."
aliases: ["wp_prepare_json_value_for_client", "wp_prepare_json_schema_for_client", "empty array json object", "ability empty object", "json [] instead of {}", "output_schema object", "ability result json"]
updated: 2026-12-20
---

## Why

PHP has one type for lists and maps, so `wp_json_encode( array() )` is `[]`. A client that expects an object from a schema of `type: object` then gets an array. WordPress fixes this at the edge of the API. `wp_prepare_json_schema_for_client()` (since 7.1) turns an empty `default` of an object schema into `{}`. The new `wp_prepare_json_value_for_client( $value, $schema )` (7.2) does the same for results, including nested properties and array items. The Abilities REST API and the AI Client use it, so an ability that returns `array()` for an object schema now answers `{}`; clients that tested for `[]` break, and an array schema still answers `[]`. A direct `$ability->execute()` call returns the callback result untouched, so a custom transport must prepare it before encoding. The helper changes representation only: it does not validate, fill defaults or check permission. If a schema allows both object and array, the value is not forced to `{}`. State `type` in the output schema, also for nested properties whose empty value matters.

## Right

```php
<?php
$result = $ability->execute( $input );

if ( is_wp_error( $result ) ) {
	return $result;
}

return wp_json_encode(
	wp_prepare_json_value_for_client( $result, $ability->get_output_schema() )
);
```

## Test

Register an ability whose output schema is `array( 'type' => 'object' )` and that returns `array()`. Calling it over REST on 7.2 gives `{}`; `wp_json_encode( $ability->execute() )` still gives `[]`.

## Applies to

Ability authors and custom transports on WordPress 7.2 and later. On older versions the function does not exist, so guard it with `function_exists()`.
