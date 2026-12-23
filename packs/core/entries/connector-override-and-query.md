---
slug: connector-override-and-query
title: "Connectors: change a registered connector with unregister and register"
type: change
status: released
wordpress:
  min: "7.0"
source: "https://make.wordpress.org/core/2026/03/18/introducing-the-connectors-api-in-wordpress-7-0/"
summary: "Duplicate connector IDs are rejected, so a plugin that changes a built-in or discovered connector calls is_registered(), unregister() and register() on wp_connectors_init; outside that action it reads with wp_get_connector()."
fix: "On wp_connectors_init check is_registered(), take the array from unregister(), change it and register it again; elsewhere use wp_is_connector_registered(), wp_get_connector() and wp_get_connectors()."
aliases: ["wp_is_connector_registered", "wp_get_connectors", "WP_Connector_Registry", "override connector description", "unregister connector", "connector logo_url", "connector plugin file", "ai provider connector discovery"]
updated: 2026-12-20
---

## Why

Core registers connectors for Anthropic, Google and OpenAI, then adds one for every provider found in the AI client registry, so an AI provider plugin needs no connector code. After that `wp_connectors_init` runs with the `WP_Connector_Registry`. The registry refuses a second connector with the same ID, so changing a name or description is three steps: check `is_registered()`, take the data from `unregister()`, change it, call `register()` with the same ID. Calling `unregister()` for an unknown ID triggers `_doing_it_wrong()`. IDs use lowercase letters, digits, underscores and hyphens.

Registry methods belong inside that action. Elsewhere, from `init` on, use `wp_is_connector_registered( $id )`, `wp_get_connector( $id )` (an array or `null`) and `wp_get_connectors()` (all, keyed by ID). The array can hold `logo_url`, and `plugin.file`, the main file relative to the plugins folder, which the screen uses to show an install or activate button. Keys saved in the database are masked in the interface but not encrypted.

## Right

```php
<?php
add_action(
	'wp_connectors_init',
	function ( WP_Connector_Registry $registry ) {
		if ( ! $registry->is_registered( 'anthropic' ) ) {
			return;
		}
		$connector                = $registry->unregister( 'anthropic' );
		$connector['description'] = __( 'Used for drafts on this site.', 'acme' );
		$registry->register( 'anthropic', $connector );
	}
);
```

## Test

Open the Connectors screen on 7.0 and check the new description on the card. Remove the `is_registered()` check on a site where the connector does not exist and see the `_doing_it_wrong()` notice. Call `wp_get_connector( 'anthropic' )` on `init` and check the array.

## Applies to

Plugins that adjust connectors on WordPress 7.0 and later. Registering a new connector is shown in the entry on building a connector.
