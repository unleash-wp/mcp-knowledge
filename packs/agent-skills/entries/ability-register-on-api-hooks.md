---
slug: ability-register-on-api-hooks
title: "Ability registered outside the Abilities API actions"
type: guide
status: released
wordpress:
  min: "6.9"
source: "https://developer.wordpress.org/reference/functions/wp_register_ability/"
summary: "wp_register_ability() works only during wp_abilities_api_init and categories only during wp_abilities_api_categories_init; elsewhere the call returns null and logs a notice."
fix: "Register categories on wp_abilities_api_categories_init and abilities on wp_abilities_api_init."
aliases: ["wp_abilities_api_init", "wp_abilities_api_categories_init", "wp_register_ability", "register ability", "ability category"]
updated: 2026-12-20
---

## Why

An ability registered on `init` or at file load is never added: `wp_register_ability()` checks `doing_action( 'wp_abilities_api_init' )`, calls `_doing_it_wrong()` and returns null, so the REST list and every client stay empty. An ability also needs a category that exists when it is registered. WordPress builds the category registry first and fires `wp_abilities_api_categories_init` for it, so categories registered on that action are always ready when abilities follow.

## Wrong

```php
<?php
add_action( 'init', function () {
	wp_register_ability( 'acme/get-info', array(
		'label'               => __( 'Get site info', 'acme' ),
		'description'         => __( 'Returns basic site information.', 'acme' ),
		'category'            => 'acme',
		'execute_callback'    => 'acme_get_info',
		'permission_callback' => 'acme_can_read_info',
	) );
} );
```

## Right

```php
<?php
add_action( 'wp_abilities_api_categories_init', function () {
	wp_register_ability_category( 'acme', array(
		'label'       => __( 'Acme', 'acme' ),
		'description' => __( 'Abilities provided by Acme.', 'acme' ),
	) );
} );

add_action( 'wp_abilities_api_init', function () {
	wp_register_ability( 'acme/get-info', array(
		'label'               => __( 'Get site info', 'acme' ),
		'description'         => __( 'Returns basic site information.', 'acme' ),
		'category'            => 'acme',
		'execute_callback'    => 'acme_get_info',
		'permission_callback' => 'acme_can_read_info',
	) );
} );
```

## Test

With debugging on, load any page and confirm that no `_doing_it_wrong` notice names the ability. Call `wp_has_ability( 'acme/get-info' )` after `init` and expect true.

## Applies to

Plugins and themes on WordPress 6.9 and later that add abilities or categories. Category slugs use lowercase letters, digits and single dashes only.
