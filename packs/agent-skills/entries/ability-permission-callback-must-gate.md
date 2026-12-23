---
slug: ability-permission-callback-must-gate
title: "Ability permission_callback that lets everyone in"
type: security
status: released
wordpress:
  min: "6.9"
source: "https://developer.wordpress.org/reference/functions/wp_register_ability/"
summary: "An ability exists to be called by remote clients, so its permission_callback must check a capability that fits what the ability does; __return_true, a literal true or is_user_logged_in() gate nothing."
fix: "Return current_user_can() with the narrowest capability that matches the ability, and check the object when the input names one."
aliases: ["permission_callback ability", "ability permission", "__return_true ability", "required_capabilities", "is_user_logged_in", "secure MCP access"]
updated: 2026-12-20
---

## Why

Core requires a callable `permission_callback` but cannot judge what it returns. An ability with `__return_true` can be run by every caller that reaches REST or MCP, and `is_user_logged_in()` lets in subscribers, who often hold only `read`. Copying the callback of a public REST route is a typical source: the route may be open on purpose, the ability that writes through it is not. Take the gate from where the plugin really enforces it, such as the capability map of the post type, not from a docblock. From WordPress 7.2 an ability may declare `required_capabilities` instead of a callback.

## Wrong

```php
<?php
wp_register_ability( 'acme/delete-book', array(
	'label'               => __( 'Delete book', 'acme' ),
	'description'         => __( 'Deletes a book.', 'acme' ),
	'category'            => 'acme',
	'execute_callback'    => 'acme_delete_book',
	'permission_callback' => '__return_true',
) );
```

## Right

```php
<?php
wp_register_ability( 'acme/delete-book', array(
	'label'               => __( 'Delete book', 'acme' ),
	'description'         => __( 'Deletes a book.', 'acme' ),
	'category'            => 'acme',
	'execute_callback'    => 'acme_delete_book',
	'input_schema'        => array(
		'type'       => 'object',
		'properties' => array( 'id' => array( 'type' => 'integer', 'minimum' => 1 ) ),
		'required'   => array( 'id' ),
	),
	'permission_callback' => function ( $input ) {
		return current_user_can( 'delete_post', $input['id'] );
	},
) );
```

## Test

Call `$ability->check_permissions( $input )` as a visitor, a subscriber and an administrator. Only the roles that may do the action in wp-admin may get true; the others must get false or a `WP_Error`.

## Applies to

Every ability, most of all those that write or return private data. Public read-only abilities may be open, with the reason written next to the registration. The examples use the category acme, which must be registered first, see ability-register-on-api-hooks.
