---
slug: rest-custom-sanitize-skips-validation
title: "REST argument with a custom sanitize_callback is not validated"
type: guide
status: released
wordpress:
  min: "4.7"
source: "https://developer.wordpress.org/rest-api/extending-the-rest-api/adding-custom-endpoints/"
summary: "A REST argument that sets its own sanitize_callback loses the default schema check, so type, enum and range are no longer enforced unless validate_callback is set too."
fix: "Add 'validate_callback' => 'rest_validate_request_arg' next to a custom sanitize_callback, or drop the custom callback."
aliases: ["sanitize_callback", "validate_callback", "rest_validate_request_arg", "validate REST arguments", "validate parameter", "enum not validated"]
updated: 2026-12-20
---

## Why

An argument that declares a `type` but no `sanitize_callback` gets `rest_parse_request_arg()` as its sanitizer, which validates the value against the argument schema first and then sanitizes it. Once the argument names its own `sanitize_callback`, that default is skipped. `has_valid_params()` only runs a `validate_callback` when one is set, so `enum`, `minimum`, `format` and `type` are never checked and the callback receives whatever the client sent, cleaned by a function that knows nothing about the schema.

## Wrong

```php
<?php
'args' => array(
	'status' => array(
		'type'              => 'string',
		'enum'              => array( 'draft', 'publish' ),
		'sanitize_callback' => 'sanitize_text_field',
	),
),
```

## Right

```php
<?php
'args' => array(
	'status' => array(
		'type'              => 'string',
		'enum'              => array( 'draft', 'publish' ),
		'validate_callback' => 'rest_validate_request_arg',
		'sanitize_callback' => 'sanitize_text_field',
	),
),
```

## Test

Send `status=banana` to the route. The answer must be 400 with the code `rest_invalid_param`. Without the fix the request reaches the route callback.

## Applies to

Route arguments in `register_rest_route()` and controller `get_collection_params()` on WordPress 4.7 and later. Arguments without a custom `sanitize_callback` already validate through their schema.
