---
slug: ability-meta-public-flag
title: "Ability meta.public: one flag for REST and other clients, and how show_in_rest overrides it"
type: change
status: released
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/08/04/a-unified-public-exposure-flag-for-abilities-in-wordpress-7-1/"
summary: "Since WordPress 7.1 an ability can set meta.public to mark it as meant for external clients; show_in_rest falls back to it, an explicit channel flag wins, and none of it replaces permission_callback."
fix: "Set meta.public for a general opt-in, set show_in_rest or mcp.public to override one channel, and keep a real permission_callback."
aliases: ["meta public ability", "show_in_rest ability", "ability public flag", "ability exposure", "expose ability to rest", "wp-abilities/v1/abilities", "core/get-user-info", "core/get-environment-info", "ability meta resolved public"]
updated: 2026-12-20
---

## Why

An ability is hidden from the REST routes unless its meta says otherwise. Before 7.1 each channel had its own flag, such as `show_in_rest`. WordPress 7.1 adds `meta.public` as the general intent. Core resolves REST exposure as: the explicit `show_in_rest`, else `public`, else `false`. A value of `false` is kept and does not fall through; only a missing or `null` value does. So `public => true` with `show_in_rest => false` stays out of REST, and `public => false` with `show_in_rest => true` is in. The resolved meta of every ability now has a boolean `public`, `false` by default, and the REST meta schema lists it. The MCP adapter is meant to read the same flag, with `mcp.public` as its own override.

The flag only controls discovery. It does not run any check when the ability is executed, so the `permission_callback` still decides who may call it. Do not treat `public` or `show_in_rest` as a security boundary, and do not set them on an ability that returns private data just to test it.

Core abilities use it too: `core/get-site-info`, `core/get-user-info` and `core/get-environment-info` set `public`. `core/get-user-info` now also returns `first_name`, `last_name`, `nickname`, `description` and `user_url`, and both user and environment abilities accept an optional `fields` list that limits the result.

## Right

```php
<?php
wp_register_ability(
	'acme/export-users',
	array(
		'label'               => __( 'Export users', 'acme' ),
		'description'         => __( 'Exports user data as CSV.', 'acme' ),
		'category'            => 'acme',
		'execute_callback'    => 'acme_export_users',
		'permission_callback' => static function () {
			return current_user_can( 'export' );
		},
		'meta'                => array(
			'public'       => true,
			'show_in_rest' => false, // Keep it out of REST, offer it to other clients.
		),
	)
);
```

## Test

Call `wp_get_ability( 'acme/export-users' )->get_meta()`: `public` is `true`, `show_in_rest` is `false`. Remove the `show_in_rest` line: `show_in_rest` becomes `true`, and a logged-in user with the capability finds it at `/wp-json/wp-abilities/v1/abilities`.

## Applies to

Plugins that register abilities on WordPress 7.1 and later. On 6.9 and 7.0 `public` is ignored and `show_in_rest` alone decides. Code that lists abilities for another client should use the same order: channel value, then `public`, then the channel default.
