---
slug: ability-permission-callback-receives-input
title: "Ability callback written like a REST callback"
type: guide
status: released
wordpress:
  min: "6.9"
source: "https://github.com/WordPress/wordpress-develop/blob/6a222c3a55efc98072b6acfed96ddabc0eb531d1/src/wp-includes/abilities-api/class-wp-ability.php"
summary: "An ability's permission and execute callbacks receive the validated input value, not a WP_REST_Request, and they receive nothing when the ability has no input_schema."
fix: "Read values from the $input argument and declare an input_schema when the callback needs input."
aliases: ["WP_REST_Request ability", "permission_callback input", "execute_callback argument", "Ability Callback Argument", "invoke_callback", "empty input_schema"]
updated: 2026-12-20
---

## Why

`WP_Ability::invoke_callback()` passes one argument, the input, and only when `input_schema` is not empty. The callback never sees a request object, even when the ability is run through REST, because the run controller unwraps the request first. Code copied from a REST controller therefore calls methods on an array, and a callback that reads `$input` without a schema gets an `ArgumentCountError`, which since WordPress 7.1 is returned as `ability_callback_exception`, or a null.

## Wrong

```php
<?php
'permission_callback' => function ( $request ) {
	return current_user_can( 'edit_post', $request->get_param( 'id' ) );
},
```

## Right

```php
<?php
'input_schema'        => array(
	'type'       => 'object',
	'properties' => array(
		'id' => array( 'type' => 'integer', 'minimum' => 1 ),
	),
	'required'   => array( 'id' ),
),
'permission_callback' => function ( $input ) {
	return current_user_can( 'edit_post', $input['id'] );
},
```

## Test

Run the ability once through `wp_get_ability( ... )->execute( $input )` and once through the REST run route. Both paths must reach the callback with an array and give the same permission result.

## Applies to

Permission and execute callbacks of abilities on WordPress 6.9 and later.
