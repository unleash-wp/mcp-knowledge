---
slug: ability-resource-missing-mcp-uri
topic: mcp-adapter
title: "Resource ability without meta.mcp.uri is missing from the MCP resource list"
type: ai-mistake
status: released
wordpress:
  min: "6.9"
source: "https://github.com/WordPress/mcp-adapter/blob/c1eff3f6f039f8ec76b5a20961a1733e8f59a13f/includes/Domain/Resources/RegisterAbilityAsMcpResource.php"
summary: "The MCP adapter lists an ability as a resource only when meta.mcp.type is resource and meta.mcp.uri holds a valid URI. Without the URI the resource is left out and the reason is only written to the error log."
fix: "Set meta.mcp.type to resource, meta.mcp.uri to a unique valid URI and meta.mcp.public to true."
aliases: ["MCP resource", "mcp.uri", "resource_uri_not_found", "ability as resource", "MCP resources/list empty", "meta mcp type resource"]
updated: 2026-12-20
---

## Why

The adapter's default server picks abilities for its resource list by `meta.mcp.type`, and only public ones. For each of them it builds the resource record and needs a URI. If `meta.mcp.uri` is missing, the build returns a `WP_Error` with the code `resource_uri_not_found`, the adapter writes the message to its error handler and carries on without that resource. Nothing is shown in the admin, the REST routes still work, and the ability looks registered. A URI that is not valid, or that another resource already uses, is left out in the same way. A `uri` placed directly in `meta` is read as a deprecated fallback and logs a notice.

## Wrong

```php
<?php
wp_register_ability( 'acme/site-info', array(
	'label'               => __( 'Site info', 'acme' ),
	'description'         => __( 'Name and URL of this site.', 'acme' ),
	'category'            => 'acme',
	'execute_callback'    => static fn() => array( 'name' => get_bloginfo( 'name' ), 'url' => home_url() ),
	'permission_callback' => static fn() => current_user_can( 'read' ),
	'meta'                => array( 'mcp' => array( 'public' => true, 'type' => 'resource' ) ),
) );
```

## Right

```php
<?php
wp_register_ability( 'acme/site-info', array(
	'label'               => __( 'Site info', 'acme' ),
	'description'         => __( 'Name and URL of this site.', 'acme' ),
	'category'            => 'acme',
	'execute_callback'    => static fn() => array( 'name' => get_bloginfo( 'name' ), 'url' => home_url() ),
	'permission_callback' => static fn() => current_user_can( 'read' ),
	'meta'                => array(
		'mcp' => array(
			'public' => true,
			'type'   => 'resource',
			'uri'    => 'wordpress://acme/site-info',
		),
	),
) );
```

## Test

Connect an MCP client to the default server and call `resources/list`. Without the URI the ability is not in the list and the PHP error log contains `Resource URI not found in ability meta`. With the URI it appears under that address.

## Applies to

Abilities with `meta.mcp.type` set to `resource` that the default server of the MCP adapter should list. Registration must run on `wp_abilities_api_init` and the category must exist, see the entry on registration hooks. Tools need no URI.
