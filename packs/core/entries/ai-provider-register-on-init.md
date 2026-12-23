---
slug: ai-provider-register-on-init
title: "How an AI provider plugin registers with the AI client and gets its connector"
type: guide
status: released
wordpress:
  min: "7.0"
source: "https://github.com/WordPress/wordpress-develop/blob/7.2/src/wp-includes/connectors.php"
summary: "A provider registers its class with AiClient::defaultRegistry() on init before priority 15; core then creates the connector and the key setting by itself."
fix: "Call registerProvider() on init with priority 5 and register no connector and no key option of your own."
aliases: ["registerProvider", "AiClient::defaultRegistry", "custom ai provider", "add local llm provider", "connector not showing", "provider plugin"]
updated: 2026-12-22
---

## Why

To add a model service that core does not know, you write a provider class for the PHP AI Client and register it. Core builds the list of connectors on `init` at priority 15 and reads the registry at that moment. A provider that registers later is known to the client but has no card on the Connectors screen and gets no saved key. The provider plugins of the AI team use priority 5.

You do not call `wp_connectors_init` for this. For a provider that authenticates with an API key, core creates the option `connectors_ai_{id}_api_key`, with hyphens in the ID turned into underscores, and also reads a constant and an environment variable named after the ID, such as `ACME_API_KEY`. Core then hands the key to the registry, so the model classes receive it without reading any option.

## Right

```php
<?php
use WordPress\AiClient\AiClient;

add_action(
	'init',
	function () {
		if ( ! class_exists( AiClient::class ) ) {
			return;
		}
		$registry = AiClient::defaultRegistry();
		if ( ! $registry->hasProvider( Acme_Provider::class ) ) {
			$registry->registerProvider( Acme_Provider::class );
		}
	},
	5
);
```

## Test

Open the Connectors screen: the provider has its own card with a key field. Move the priority to 20 and the card is gone.

## Applies to

Plugins that add a model service on WordPress 7.0 and later. `Acme_Provider` stands for a class that extends the provider base classes of the PHP AI Client. A service that is not a model provider uses a connector of its own instead.
