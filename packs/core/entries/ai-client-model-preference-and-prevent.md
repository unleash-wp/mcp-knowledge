---
slug: ai-client-model-preference-and-prevent
title: "AI client: using_model_preference, result objects and wp_ai_client_prevent_prompt"
type: change
status: released
wordpress:
  min: "7.0"
source: "https://make.wordpress.org/core/2026/03/24/introducing-the-ai-client-in-wordpress-7-0/"
summary: "The prompt builder takes a model preference that is only a hint, offers generate_*_result() methods with provider and token data, and a filter wp_ai_client_prevent_prompt that blocks a prompt so the is_supported checks turn false."
fix: "Treat using_model_preference() as optional, use generate_text_result() when you need provider or usage data, and use wp_ai_client_prevent_prompt for site-wide limits."
aliases: ["using_model_preference", "wp_ai_client_prevent_prompt", "generate_text_result", "GenerativeAiResult", "getTokenUsage", "as_json_response", "prompt builder methods", "limit ai to admins", "ai client rest endpoint", "rest_ensure_response ai"]
updated: 2026-12-22
---

## Why

A plugin does not choose which providers a site has, since they come from the Connectors screen. `using_model_preference()` takes model IDs in order of wish. The client picks the first one that is available and otherwise any model that can do the job, so the feature must work without it. To see which model answered, call `generate_text_result()` (or the image, speech and video variants) instead of `generate_text()`. The returned result has `getTokenUsage()`, `getProviderMetadata()` and `getModelMetadata()`, can be passed straight to `rest_ensure_response()`, and a `WP_Error` can be passed the same way and keeps a fitting HTTP status.

`as_json_response( $schema )` asks for JSON that fits a schema; the text still has to be decoded and checked, because it comes from a model. The `is_supported_for_*()` methods compare the builder with the models of the configured providers and send no prompt. When no model list is cached yet, they fetch it from the provider over HTTP first.

The filter `wp_ai_client_prevent_prompt` receives `$prevent` and the builder. Returning true stops the prompt: no call is made, the `is_supported_*()` methods return false and `generate_*()` returns a `WP_Error`. Use it for rules that apply to every plugin, such as a capability limit. The JavaScript prompt builder of the `wp-ai-client` package is not part of core; for browser features, write one REST route per feature and check the capability there.

## Right

```php
<?php
add_filter(
	'wp_ai_client_prevent_prompt',
	function ( $prevent, $builder ) {
		return $prevent || ! current_user_can( 'edit_posts' );
	},
	10,
	2
);

$result = wp_ai_client_prompt( 'Summarize the history of the printing press.' )
	->using_model_preference( 'claude-sonnet-4-6', 'gpt-5.4' )
	->generate_text_result();

if ( ! is_wp_error( $result ) ) {
	$model = $result->getModelMetadata();
}
```

## Test

Call the code as a subscriber: the prompt is prevented and `$result` is a `WP_Error`. As an editor with a provider set up, check that `$model` names the model that answered, and that the feature still works when none of the preferred models exists.

## Applies to

Plugins that call the AI client on WordPress 7.0 and later. The basic call and the error handling are in the entry on sending a prompt.
