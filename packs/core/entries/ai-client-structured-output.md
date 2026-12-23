---
slug: ai-client-structured-output
title: "Getting JSON with a fixed shape from the AI client"
type: guide
status: released
wordpress:
  min: "7.0"
source: "https://github.com/WordPress/wordpress-develop/blob/7.2/src/wp-includes/ai-client/class-wp-ai-client-prompt-builder.php"
summary: "as_json_response( $schema ) asks the model for JSON, but the result is still a string from outside that has to be decoded and validated before use."
fix: "Pass a schema to as_json_response(), decode the text with json_decode(), validate it with rest_validate_value_from_schema() and sanitize each field where it is used."
aliases: ["as_json_response", "as_output_schema", "json from llm", "structured output", "response_format", "json schema ai client"]
updated: 2026-12-22
---

## Why

Asking for JSON in the words of the prompt and cutting it out of the answer with a regular expression breaks as soon as the model adds a sentence. `as_json_response()` sets the output type to `application/json` and hands your schema to the provider. There is no `response_format` method on this builder.

The method still ends in `generate_text()`, which returns a string or a `WP_Error`. A model can stop early at its token limit, and not every provider holds itself to every part of a schema. So decode the string, check that the result is an array and validate it against the same schema. `rest_validate_value_from_schema()` returns true or a `WP_Error`. It follows the rules of request parameters, so a comma separated string passes where an array is expected, and `array_map()` on that string ends in a `TypeError`. Run `rest_sanitize_value_from_schema()` after the check to get the right types. A valid shape says nothing about safe content: a string field can still hold markup, so escape it at output.

## Right

```php
<?php
function acme_suggest_tags( string $content ) {
	$schema = array(
		'type'                 => 'object',
		'properties'           => array(
			'tags' => array(
				'type'     => 'array',
				'items'    => array( 'type' => 'string' ),
				'maxItems' => 5,
			),
		),
		'required'             => array( 'tags' ),
		'additionalProperties' => false,
	);
	$json = wp_ai_client_prompt( 'Suggest tags for this text: ' . mb_substr( $content, 0, 4000 ) )
		->as_json_response( $schema )
		->generate_text();
	if ( is_wp_error( $json ) ) {
		return $json;
	}
	$data = json_decode( $json, true );
	if ( ! is_array( $data ) ) {
		return new WP_Error( 'acme_bad_json', __( 'The answer could not be read.', 'acme' ) );
	}
	$valid = rest_validate_value_from_schema( $data, $schema, 'answer' );
	if ( is_wp_error( $valid ) ) {
		return $valid;
	}
	// The check accepts "a, b" where an array is expected, sanitizing turns it into one.
	$data = rest_sanitize_value_from_schema( $data, $schema, 'answer' );
	if ( is_wp_error( $data ) ) {
		return $data;
	}
	return array_map( 'sanitize_text_field', $data['tags'] );
}
```

## Test

Make the filter `pre_http_request` answer with a provider response whose text is `not json`, and then with a list of nine tags. The first gives `acme_bad_json`, the second the validation error. An answer with `"tags": "bread, rye"` returns two tags.

## Applies to

Any feature that reads fields from a model answer on WordPress 7.0 and later.
