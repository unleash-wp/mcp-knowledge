---
slug: ability-input-is-sanitized-in-72
title: "Ability callbacks now receive sanitized input: numbers are floats"
type: change
status: released
wordpress:
  min: "7.2"
source: "https://developer.wordpress.org/reference/classes/wp_ability/prepare_input/"
summary: "Since WordPress 7.2 execute() validates the input, sanitizes it against input_schema, validates again if it changed, and only then calls the permission and execute callbacks; number becomes float, integer becomes int, and a sanitize error stops with ability_invalid_input."
fix: "Compare schema numbers as numbers, not with ===, read the prepared value in both callbacks, and do not rely on raw input shapes the schema does not describe."
aliases: ["wp_ability prepare_input", "ability input float", "ability_invalid_input", "ability number integer type", "abilities 7.2 input changed", "sanitize ability input", "ability schema cast", "wp_ability_validate_input"]
updated: 2026-12-20
---

## Why

Until WordPress 7.1 the callbacks of an ability received the input as it was after validation. In 7.2 `WP_Ability::execute()` calls `prepare_input()` first: the input is normalized (a schema `default` replaces null), validated, sanitized with the same rules as REST arguments (`rest_sanitize_value_from_schema()`), and validated again when sanitizing changed it. The `permission_callback` and the `execute_callback` both get this prepared value. Two effects reach plugin code. A property of type `number` arrives as a float and one of type `integer` as an int, whatever the caller sent, so `10 === $input['price']` is false for `10.0`. And when sanitizing produces an error, even deep inside a nested array, the call ends with `ability_invalid_input` before any callback runs; there is no fallback to the raw value. The reverse is also true for the better: a string `"5"` for an integer property now arrives as `5`. This also covers REST runs by GET or DELETE, where every query value is text: 7.1 coerced such input to the schema types in the REST controller only, and 7.2 does it inside `execute()` for every caller. Code that took numbers from an ability and passed them to something strict about integers, such as an array key or a database ID, casts at that point.

## Wrong

```php
<?php
add_action(
	'wp_abilities_api_init',
	static function () {
		wp_register_ability(
			'acme/discount',
			array(
				'label'               => __( 'Discount', 'acme' ),
				'description'         => __( 'Applies a discount.', 'acme' ),
				'category'            => 'site',
				'input_schema'        => array(
					'type'       => 'object',
					'properties' => array(
						'percent' => array( 'type' => 'number' ),
					),
				),
				'execute_callback'    => static function ( $input ) {
					// With 7.2 the value is 10.0, so this never matches.
					return 10 === $input['percent'] ? 'ten' : 'other';
				},
				'permission_callback' => static function () {
					return current_user_can( 'manage_options' );
				},
			)
		);
	}
);
```

## Right

```php
<?php
add_action(
	'wp_abilities_api_init',
	static function () {
		wp_register_ability(
			'acme/discount',
			array(
				'label'               => __( 'Discount', 'acme' ),
				'description'         => __( 'Applies a discount.', 'acme' ),
				'category'            => 'site',
				'input_schema'        => array(
					'type'       => 'object',
					'properties' => array(
						'percent' => array( 'type' => 'number' ),
					),
				),
				'execute_callback'    => static function ( $input ) {
					return 10.0 === (float) $input['percent'] ? 'ten' : 'other';
				},
				'permission_callback' => static function () {
					return current_user_can( 'manage_options' );
				},
			)
		);
	}
);
```

## Test

On 7.2, after the `wp_abilities_api_init` action has run, call `wp_get_ability( 'acme/discount' )->execute( array( 'percent' => 10 ) )`. The first version returns `other`, the second `ten`. Send `array( 'percent' => 'ten' )`: the call fails with `ability_invalid_input` and no callback runs.

## Applies to

`WP_Ability::execute()` and the REST run route of abilities on WordPress 7.2 and later. The `wp_ability_validate_input` filter runs again with the sanitized value when sanitizing changes it.
