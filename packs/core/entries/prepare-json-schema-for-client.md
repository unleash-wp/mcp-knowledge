---
slug: prepare-json-schema-for-client
title: "Sending a WordPress schema to a client with wp_prepare_json_schema_for_client()"
type: change
status: released
topic: abilities-api
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/07/31/json-schema-preparation-for-client-compatibility-in-wordpress-7-1/"
summary: "Since WordPress 7.1 wp_prepare_json_schema_for_client() turns a WordPress-style schema into portable Draft 4: per-property required becomes a list, callbacks are dropped and an empty object default encodes as an object."
fix: "Keep the original schema for PHP, and pass a prepared copy to anything outside PHP such as a custom REST route, a script, an MCP tool or an AI function declaration."
aliases: ["wp_prepare_json_schema_for_client", "wp_get_json_schema_allowed_keywords", "wp_json_schema_allowed_keywords", "json schema draft-04 wordpress", "required true property schema", "schema for ai function declaration", "ability schema rest response", "empty object default []"]
updated: 2026-12-20
---

## Why

WordPress schemas carry habits that other tools cannot read. A property may say `'required' => true`, which Draft 4 does not know, a property may hold `sanitize_callback` or `validate_callback`, which are PHP functions, and `'default' => array()` on an object encodes as `[]` in JSON. A client validator then rejects the schema or the default. Core now prepares its own output. Ability input and output schemas in `/wp-json/wp-abilities/v1/abilities` are prepared, and the AI Client prepares the input schema of an ability before it builds a function declaration. So a schema read from the REST response can differ from `$ability->get_input_schema()`, which stays as registered.

Call the function yourself when your code gives a schema to something outside PHP. The second argument is a profile: `draft-04` (default) keeps references and composition keywords such as `$ref`, `allOf` and `definitions`, and `rest-api` keeps only the keywords REST routes understand. The result is a copy. Never store it back as the schema of an ability, because PHP validation relies on the original. Preparing does not make WordPress validate against a kept keyword, and an AI provider may still accept fewer keywords than Draft 4. Extra keywords can be allowed with the `wp_json_schema_allowed_keywords` filter, but only add ones the receiving client understands.

## Right

```php
<?php
$acme_schema = array(
	'type'       => 'object',
	'properties' => array(
		'title' => array(
			'type'              => 'string',
			'required'          => true,
			'sanitize_callback' => 'sanitize_text_field',
		),
	),
	'default'    => array(),
);

// A copy for the client. $acme_schema stays as it is for PHP.
$acme_client_schema = wp_prepare_json_schema_for_client( $acme_schema );
wp_add_inline_script( 'acme-app', 'window.acmeSchema = ' . wp_json_encode( $acme_client_schema ) . ';', 'before' );
```

## Test

Print `wp_json_encode( $acme_client_schema )`: `required` is `["title"]` on the object, the property holds only `type`, and `default` is `{}`. Print the original: unchanged.

## Applies to

Custom REST routes, scripts, MCP tools and AI integrations that publish a schema, on WordPress 7.1 and later. On older versions the function does not exist; the schema must be cleaned by hand.
