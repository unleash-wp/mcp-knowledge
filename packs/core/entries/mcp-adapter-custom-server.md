---
slug: mcp-adapter-custom-server
title: "Registering an own MCP server with create_server()"
type: guide
status: released
wordpress:
  min: "6.9"
source: "https://github.com/WordPress/mcp-adapter/blob/c1eff3f6f039f8ec76b5a20961a1733e8f59a13f/includes/Core/McpAdapter.php"
summary: "create_server() of the MCP Adapter works only inside mcp_adapter_init, takes its values by position, and offers every ability you name, public or not."
fix: "Hook mcp_adapter_init, name each ability in the tools list, pass a transport permission callback and check the return value for WP_Error."
aliases: ["create_server", "mcp_adapter_init", "custom mcp server", "HttpTransport", "invalid_timing", "mcp tools list"]
updated: 2026-12-22
---

## Why

An own server gives each ability its own tool, with a name such as `acme-get-orders`. The action `mcp_adapter_init` passes the adapter. A call anywhere else returns a `WP_Error` with the code `invalid_timing`, and a second server with the same ID is refused as well.

The arguments are: ID, route namespace, route, name, description, version, transport classes, error handler, observability handler, tools, resources, prompts and the permission callback. There is no array form. Over MCP, the `meta.public` flag only decides what the default server offers. A name you write into the tools list is offered by your server even without the flag, so the list is a decision about access. Do not copy the adapter into your plugin with Composer; loading it that way is deprecated since 0.7.0.

## Right

```php
<?php
add_action(
	'mcp_adapter_init',
	function ( $adapter ) {
		$result = $adapter->create_server(
			'acme-shop',
			'acme',
			'mcp',
			'Acme shop',
			'Read access to orders.',
			'1.0.0',
			array( \WP\MCP\Transport\HttpTransport::class ),
			\WP\MCP\Infrastructure\ErrorHandling\ErrorLogMcpErrorHandler::class,
			null,
			array( 'acme/get-orders' ),
			array(),
			array(),
			static function () {
				return current_user_can( 'manage_options' );
			}
		);
		if ( is_wp_error( $result ) ) {
			error_log( $result->get_error_message() );
		}
	}
);
```

## Test

Send an `initialize` request as an administrator to `/wp-json/acme/mcp`, then `tools/list` with the `Mcp-Session-Id` header from the answer; a request without it gets status 400. The one tool is in the list, and `wp mcp-adapter list` shows the server. A subscriber gets status 403.

## Applies to

Plugins that offer a fixed set of tools with MCP Adapter 0.7 on WordPress 6.9 and later. The hook never fires when the adapter is not active, so nothing breaks then.
