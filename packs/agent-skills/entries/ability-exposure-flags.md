---
slug: ability-exposure-flags
title: "Ability registered but invisible to REST and MCP clients"
type: guide
status: released
wordpress:
  min: "6.9"
source: "https://github.com/WordPress/mcp-adapter/blob/c1eff3f6f039f8ec76b5a20961a1733e8f59a13f/docs/guides/creating-abilities.md"
summary: "Abilities are private by default: meta.show_in_rest opens the wp-abilities/v1 REST routes, and the MCP adapter lists only abilities with meta.public or meta.mcp.public set to true."
fix: "Set meta.show_in_rest for REST and meta.mcp.public for MCP, or meta.public on WordPress 7.1 and later for both."
aliases: ["show_in_rest ability", "mcp public", "meta public", "ability not visible", "rest_ability_not_found", "MCP Adapter"]
updated: 2026-12-20
---

## Why

An ability without exposure flags exists only for PHP callers. The REST list leaves it out and a direct run answers 404 with `rest_ability_not_found`. The MCP adapter does the same for its default server, so an ability can work in PHP and be missing for every agent. The flags are separate switches: `show_in_rest` controls `wp-abilities/v1`, `mcp.public` controls the adapter. Since WordPress 7.1 `meta.public` seeds `show_in_rest`, and the adapter reads `meta.public` too, with an explicit `meta.mcp.public` taking priority for MCP.

## Wrong

```php
<?php
wp_register_ability( 'acme/list-books', array(
	'label'               => __( 'List books', 'acme' ),
	'description'         => __( 'Lists books.', 'acme' ),
	'category'            => 'acme',
	'execute_callback'    => 'acme_list_books',
	'permission_callback' => 'acme_can_read_books',
) );
```

## Right

```php
<?php
wp_register_ability( 'acme/list-books', array(
	'label'               => __( 'List books', 'acme' ),
	'description'         => __( 'Lists books.', 'acme' ),
	'category'            => 'acme',
	'execute_callback'    => 'acme_list_books',
	'permission_callback' => 'acme_can_read_books',
	'meta'                => array(
		'show_in_rest' => true,
		'mcp'          => array( 'public' => true ),
	),
) );
```

## Test

Request `/wp-json/wp-abilities/v1/abilities` as an authorized user and look for the name. Open the MCP endpoint, list tools and look for the ability. Remove the flag and confirm that both lists drop it.

## Applies to

Abilities that outside clients should discover. Exposing means that anyone passing the permission callback can run it, so check that callback first. The examples use the category acme, which must be registered first, see ability-register-on-api-hooks.
