---
slug: ability-schema-callbacks-do-not-run
title: "validate_callback or sanitize_callback inside an ability schema"
type: ai-mistake
status: released
wordpress:
  min: "6.9"
source: "https://github.com/WordPress/wordpress-develop/blob/7.2/src/wp-includes/abilities-api/class-wp-ability.php"
summary: "Abilities check input with the JSON Schema only. The validate_callback and sanitize_callback keys known from register_rest_route() are never called, so the rule they hold does not run."
fix: "Describe the shape in the schema and add custom rules with the wp_ability_validate_input filter (7.1 and later) or in execute_callback."
aliases: ["ability validate_callback", "wp_ability_validate_input", "ability sanitize_callback", "input_schema callback", "ability validation", "ability custom validation"]
signals:
  - match: '[''"](?:input|output)_schema[''"]\s*=>[^;]{0,800}?[''"](?:validate_callback|sanitize_callback)[''"]\s*=>'
    class: context
    language: php
    condition: "Is the callback inside the input_schema or output_schema of this ability?"
updated: 2026-12-20
---

## Why

Route arguments of the REST API run their own callbacks, so people copy that style into an ability schema. `WP_Ability` instead validates with `rest_validate_value_from_schema()` and, since WordPress 7.2, sanitizes with `rest_sanitize_value_from_schema()`. Both read the schema keywords such as `type`, `format`, `minLength` and `enum`. Neither calls a per-property callback, so a rule written there is silently skipped and invalid input reaches `execute_callback`. Abilities exist since WordPress 6.9 and the callbacks never ran there either. The extension point, the `wp_ability_validate_input` filter, only exists since WordPress 7.1, so on 6.9 and 7.0 the rule goes into `execute_callback`.

## Wrong

```php
<?php
wp_register_ability( 'acme/send-note', array(
	'label'               => __( 'Send note', 'acme' ),
	'description'         => __( 'Sends a note to one address.', 'acme' ),
	'category'            => 'acme',
	'input_schema'        => array(
		'type'       => 'object',
		'properties' => array(
			'to' => array( 'type' => 'string', 'validate_callback' => 'is_email' ),
		),
	),
	'execute_callback'    => 'acme_send_note',
	'permission_callback' => static fn() => current_user_can( 'manage_options' ),
) );
```

## Right

```php
<?php
wp_register_ability( 'acme/send-note', array(
	'label'               => __( 'Send note', 'acme' ),
	'description'         => __( 'Sends a note to one address.', 'acme' ),
	'category'            => 'acme',
	'input_schema'        => array(
		'type'                 => 'object',
		'properties'           => array( 'to' => array( 'type' => 'string', 'format' => 'email' ) ),
		'required'             => array( 'to' ),
		'additionalProperties' => false,
	),
	'execute_callback'    => 'acme_send_note',
	'permission_callback' => static fn() => current_user_can( 'manage_options' ),
) );

add_filter(
	'wp_ability_validate_input',
	static function ( $is_valid, $input, $ability_name ) {
		if ( 'acme/send-note' !== $ability_name || is_wp_error( $is_valid ) ) {
			return $is_valid;
		}
		return is_email( $input['to'] ) ? true : new WP_Error( 'acme_invalid_email', __( 'The address is not valid.', 'acme' ) );
	},
	10,
	3
);
```

## Test

Run the ability with `to` set to `nope`. In the wrong version `execute_callback` is called with that value. In the right version `execute()` returns the `WP_Error` and the callback is never reached.

## Applies to

`input_schema` and `output_schema` of abilities. The callbacks are correct in `register_rest_route()` arguments. Keep a copy of the rule in `execute_callback` if the function can also be called without the ability.
