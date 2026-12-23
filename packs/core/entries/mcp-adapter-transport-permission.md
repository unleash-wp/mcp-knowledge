---
slug: mcp-adapter-transport-permission
title: "MCP server that lets every logged in user connect"
type: security
status: released
wordpress:
  min: "6.9"
source: "https://github.com/WordPress/mcp-adapter/blob/c1eff3f6f039f8ec76b5a20961a1733e8f59a13f/includes/Transport/HttpTransport.php"
summary: "Without a permission callback the MCP Adapter lets every user with the read capability connect over HTTP, and over STDIO the callback is not used, so each ability has to check rights itself."
fix: "Pass a transport permission callback with a fitting capability and give every ability its own permission_callback that checks the user and the object."
aliases: ["transport_permission_callback", "mcp permissions", "subscriber can use mcp", "mcp_adapter_default_transport_permission_user_capability", "mcp security"]
updated: 2026-12-22
---

## Why

When the last argument of `create_server()` is left out, the adapter asks for the capability `read`. Every subscriber has it, so on a site with open registration that is nearly everyone who signed up. The default server does the same; the filter `mcp_adapter_default_transport_permission_user_capability` raises it.

The callback is the outer door only. It is part of the HTTP transport, and the command `wp mcp-adapter serve` does not run it. What always runs is the `permission_callback` of the ability. An ability that returns true there is open to whoever reaches any server that lists it, and also to the Abilities API outside MCP. Arguments come from a model, so check the right on the object named in them.

## Wrong

```php
<?php
add_action(
	'wp_abilities_api_init',
	function () {
		wp_register_ability(
			'acme/get-draft',
			array(
				'label'               => __( 'Get draft', 'acme' ),
				'description'         => __( 'Returns one unpublished post.', 'acme' ),
				'category'            => 'site',
				'input_schema'        => array(
					'type'       => 'object',
					'properties' => array( 'id' => array( 'type' => 'integer' ) ),
					'required'   => array( 'id' ),
				),
				// The server only lets logged in people in, so this looks enough.
				'permission_callback' => '__return_true',
				'execute_callback'    => 'acme_get_draft',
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
	function () {
		wp_register_ability(
			'acme/get-draft',
			array(
				'label'               => __( 'Get draft', 'acme' ),
				'description'         => __( 'Returns one unpublished post.', 'acme' ),
				'category'            => 'site',
				'input_schema'        => array(
					'type'       => 'object',
					'properties' => array( 'id' => array( 'type' => 'integer' ) ),
					'required'   => array( 'id' ),
				),
				'permission_callback' => function ( $input ) {
					return current_user_can( 'edit_post', (int) $input['id'] );
				},
				'execute_callback'    => 'acme_get_draft',
			)
		);
	}
);
```

## Test

List the ability in a server made with `create_server()` without a callback, connect with the Application Password of a subscriber and ask for the draft of another author. The Wrong code returns it. The Right code refuses.

## Applies to

Servers and abilities used with MCP Adapter 0.7 on WordPress 6.9 and later. Pass a transport callback as a second guard, with a capability that only the people who need the server have.
