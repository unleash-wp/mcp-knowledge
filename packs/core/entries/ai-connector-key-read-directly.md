---
slug: ai-connector-key-read-directly
title: "Reading the AI key of a connector to call the provider yourself"
type: security
status: released
wordpress:
  min: "7.0"
source: "https://make.wordpress.org/core/2026/03/18/introducing-the-connectors-api-in-wordpress-7-0/"
summary: "get_option() on a connectors_ai_ setting returns the plain key, misses keys set by constant or environment variable, and every copy of it in a page, log or error leaks the site's AI account."
fix: "Do not read AI provider keys; send prompts with wp_ai_client_prompt(), which gets the key from core."
aliases: ["connectors_ai_openai_api_key", "get_option openai key", "OPENAI_API_KEY", "ai api key storage", "own api key field", "key exposed"]
updated: 2026-12-22
---

## Why

The Connectors screen masks a saved key, and the settings endpoint of the REST API does the same. That is display only. In the database the key is plain text and `get_option()` returns all of it. Core also takes a key from an environment variable or a constant first, and then the option can be empty or still hold an old key, so a plugin that reads the option works with the wrong value on a well run site.

Reading the key makes your plugin responsible for it: it lands in debug logs, in localized script data or in an export. A second key field of your own is no better, because the owner now has to keep two places safe. The AI client already has the key. A site that uses the connector approval of the AI plugin can also block a request that carries a stored key and was not approved.

## Wrong

```php
<?php
function acme_say_hello() {
	return wp_remote_post(
		'https://api.example.com/v1/responses',
		array(
			'headers' => array( 'Authorization' => 'Bearer ' . get_option( 'connectors_ai_openai_api_key' ) ),
			'body'    => wp_json_encode( array( 'model' => 'gpt-5.4', 'input' => 'Say hello.' ) ),
		)
	);
}
```

## Right

```php
<?php
function acme_say_hello() {
	return wp_ai_client_prompt( 'Say hello.' )->generate_text();
}

// A host keeps the key out of the database in wp-config.php:
// define( 'OPENAI_API_KEY', getenv( 'MY_SECRET_STORE_KEY' ) );
```

## Test

Define `OPENAI_API_KEY` in `wp-config.php` and leave the field empty. The Wrong code sends an empty key, the Right code still gets an answer. Search the page source and the debug log for the key: it is in neither.

## Applies to

Plugins that want text or images from the site's provider on WordPress 7.0 and later. A connector you register for your own service is different: there your code reads its own key, on the server only.
