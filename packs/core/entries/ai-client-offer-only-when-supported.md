---
slug: ai-client-offer-only-when-supported
title: "Showing an AI button only when the site can answer"
type: guide
status: released
wordpress:
  min: "7.0"
source: "https://developer.wordpress.org/reference/functions/wp_supports_ai/"
summary: "AI can be switched off and many sites have no provider, so ask the builder with is_supported_for_text_generation() on the server before you show an AI control."
fix: "Decide in PHP with wp_ai_client_prompt()->is_supported_for_text_generation() and the capability, and load the control only when both say yes."
aliases: ["is_supported_for_text_generation", "check if ai is available", "no ai provider configured", "hide ai button", "wp_supports_ai false"]
updated: 2026-12-22
---

## Why

The function `wp_ai_client_prompt()` exists on every site from 7.0, also where nobody set up a provider. `function_exists()` and `wp_supports_ai()` are therefore not enough: the first says that the code is there, the second only that AI was not switched off. The builder method `is_supported_for_text_generation()` compares what you want to send with the models of the configured providers and returns false when none fits. It sends no prompt and it covers `wp_supports_ai()` and the `wp_ai_client_prevent_prompt` filter. The first check can still ask a provider for its list of models over HTTP. With a persistent object cache that list is kept for a day. Without one it is fetched again on later page loads, and a failed request is never kept, so do not run the check on every front page view.

Ask with the same kind of builder you will generate with. A prompt that needs JSON or an image input can be unsupported while a plain text prompt is fine. The answer true is no promise: a key can be revoked or the account can be empty, so handle a `WP_Error` from the generating call anyway.

## Right

```php
<?php
add_action(
	'enqueue_block_editor_assets',
	function () {
		if ( ! current_user_can( 'edit_posts' ) || ! function_exists( 'wp_ai_client_prompt' ) ) {
			return;
		}
		if ( ! wp_ai_client_prompt( 'Test' )->is_supported_for_text_generation() ) {
			return;
		}
		wp_enqueue_script( 'acme-summary', plugins_url( 'build/summary.js', __FILE__ ), array( 'wp-plugins', 'wp-editor', 'wp-api-fetch' ), '1.0.0', true );
	}
);
```

## Test

Open the editor on a site without any provider: the script is not loaded. Add a provider key under Settings, Connectors, and it is. Define `WP_AI_SUPPORT` as false and it is gone again.

## Applies to

Buttons, blocks, meta boxes and settings that offer AI on WordPress 7.0 and later. The server route behind the control checks the capability again.
