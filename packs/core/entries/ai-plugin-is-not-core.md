---
slug: ai-plugin-is-not-core
title: "Using code of the WordPress AI plugin as if it were core"
type: ai-mistake
status: released
wordpress:
  min: "7.0"
source: "https://github.com/WordPress/ai/blob/1.6.0/readme.txt"
summary: "The plugin named AI by the WordPress AI team is optional: its WordPress\\AI functions, wpai_ hooks, request log and MCP switches are missing on a normal site."
fix: "Build on the core functions such as wp_ai_client_prompt(), and touch anything with the WordPress\\AI or wpai_ prefix only behind a check that the plugin is active."
aliases: ["WordPress\\AI\\has_ai_credentials", "wpai_ hooks", "WPAI_VERSION", "AI plugin experiments", "log_ai_request", "is ai plugin core"]
updated: 2026-12-22
---

## Why

Two things look alike. Core has the AI client, the connectors and the abilities. The AI plugin, made by the same team in the repository `WordPress/ai`, adds features and experiments on top, and experiments can change or go away in any release. A provider is a third thing: a small plugin such as the one for OpenAI, Anthropic or Google.

Functions in the namespace `WordPress\AI`, hooks that start with `wpai_` and the constant `WPAI_VERSION` come from the AI plugin. A call to one of them on a site without it ends in a fatal error. The plugin also has its own switches that can stop your request, for example an experiment that lets an administrator approve which plugins may use a connector. So a `WP_Error` from a prompt can come from there.

The moment of a check matters as much as the check. While a plugin file loads, no provider is registered and the functions of the AI plugin do not exist yet, so both checks answer no on every site. Ask from a hook that runs later.

## Wrong

```php
<?php
use function WordPress\AI\has_ai_credentials;

if ( has_ai_credentials() ) {
	add_action( 'add_meta_boxes', 'acme_add_box' );
}
```

## Right

```php
<?php
add_action(
	'add_meta_boxes',
	function () {
		// Asked here, because no provider is registered yet while the plugin file loads.
		if ( function_exists( 'wp_ai_client_prompt' ) && wp_ai_client_prompt( 'Test' )->is_supported_for_text_generation() ) {
			acme_add_box();
		}
	}
);

add_action(
	'init',
	function () {
		// Extra, only when the AI plugin is there. Its functions load on plugins_loaded.
		if ( function_exists( 'WordPress\\AI\\log_ai_request' ) ) {
			add_action( 'acme_tool_ran', 'acme_log_tool_run' );
		}
	}
);
```

## Test

Deactivate the AI plugin and load the admin: the Wrong code stops with an undefined function. With a provider plugin and a key, the Right code adds its box on the edit screen. Activate the AI plugin and `acme_log_tool_run` is hooked as well.

## Applies to

Plugins and themes on WordPress 7.0 and later. Do not list the AI plugin as required unless your plugin really extends its features.
