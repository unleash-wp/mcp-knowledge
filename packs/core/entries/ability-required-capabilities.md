---
slug: ability-required-capabilities
title: "required_capabilities for abilities, and prepare_input before check_permissions"
type: change
status: released
wordpress:
  min: "7.2"
source: "https://make.wordpress.org/core/2026/11/19/abilities-api-updates-in-wordpress-7-2/"
summary: "Since WordPress 7.2 an ability can list required_capabilities that every call needs; permission_callback may then be left out, wp_get_abilities() can filter with has_required_capabilities, and direct check_permissions() calls need input from prepare_input()."
fix: "Put capabilities needed by every call in required_capabilities, keep input-specific checks in permission_callback, and call prepare_input() before check_permissions()."
aliases: ["required_capabilities", "has_required_capabilities", "get_required_capabilities", "ability permission_callback optional", "ability prepare_input", "check_permissions ability", "sanitize_input_for_ability", "wp_ability_permission_result"]
updated: 2026-12-20
---

## Why

Before 7.2 every ability needed a `permission_callback`. Now `required_capabilities` takes a list of non-empty strings; each is checked with `current_user_can()` before the callback runs, and all must pass. If the list covers every call, leave `permission_callback` out; with an empty or missing list a valid callback is still required. Put only requirements of every call in the list: an input-specific rule, such as editing one given post, stays in the callback, or users who may run the ability with other input are hidden from it. `$ability->get_required_capabilities()` returns the list and REST discovery shows it. `wp_get_abilities( array( 'has_required_capabilities' => true ) )` and `?has_required_capabilities=true` on the REST collection return abilities whose requirements the current user meets; no callback runs, so an ability found this way can still refuse a given input. The `wp_ability_permission_result` filter can still change the result. A direct `check_permissions()` call does not prepare input. Call `prepare_input()` first and stop on a `WP_Error`; `normalize_input()` or `validate_input()` alone are not enough. The REST method `sanitize_input_for_ability()` is deprecated and returns the input unchanged. Code that supports older WordPress keeps its `permission_callback`, because omitting it needs 7.2.

## Right

```php
<?php
wp_register_ability(
	'acme/get-title',
	array(
		'label'                 => __( 'Get title', 'acme' ),
		'description'           => __( 'Reads the title of a post you can edit.', 'acme' ),
		'category'              => 'acme',
		'required_capabilities' => array( 'edit_posts' ),
		'input_schema'          => array( 'type' => 'integer', 'minimum' => 1 ),
		'permission_callback'   => static fn( int $id ): bool => current_user_can( 'edit_post', $id ),
		'execute_callback'      => static fn( int $id ): string => get_post_field( 'post_title', $id, 'raw' ),
	)
);

$ability = wp_get_ability( 'acme/get-title' );
$input   = $ability->prepare_input( '12' );
if ( ! is_wp_error( $input ) ) {
	$allowed = $ability->check_permissions( $input );
}
```

## Test

As a subscriber, `wp_get_abilities( array( 'has_required_capabilities' => true ) )` does not list the ability; as an editor it does, and `check_permissions( 99999 )` for a missing post is not `true`.

## Applies to

Plugins that register or run abilities on WordPress 7.2 and later, and MCP or REST integrations that call `check_permissions()` themselves.
