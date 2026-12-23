---
slug: build-ai-client-prompt
title: "How to send a prompt to an AI model with the WordPress AI client"
type: guide
status: released
wordpress:
  min: "7.0"
source: "https://developer.wordpress.org/reference/functions/wp_ai_client_prompt/"
summary: "wp_ai_client_prompt() returns a builder; check wp_supports_ai() and is_supported_for_text_generation(), call generate_text(), and treat a WP_Error as a normal outcome."
fix: "Test wp_supports_ai() and the capability, build the prompt, call generate_text(), handle WP_Error, and escape the text when you print it."
aliases: ["ai client", "wp_ai_client_prompt", "prompt ai", "generate text", "use an ai model", "llm from plugin", "ai provider", "text generation", "call ai from a plugin", "wp_supports_ai"]
signals:
  - match: 'https?://api\.(?:openai|anthropic)\.com'
    class: suggestion
    language: php
    unless: '\bwp_ai_client_prompt\s*\('
    unlessIn: file
updated: 2026-12-20
---

## Why

The builder never throws: once a call in the chain fails, the builder stays in an error state and only the generating methods return the `WP_Error`. So you check the result of `generate_text()`, not each step. Ask first whether AI is available: `wp_supports_ai()` is false when the site disabled it, and `is_supported_for_text_generation()` is false when no provider can answer; both return a boolean instead of an error. No provider is configured on many sites, so this is a normal case and the feature should switch itself off with a plain message. Check a capability and limit the length of the input before you use the site's AI access, because every person who passes the check spends it. Return the raw text and escape it where it is printed: model output is not trusted markup, and `sanitize_textarea_field()` would also cut a `<` out of honest text. Keep the system instruction short and fixed in code, and put the visitor's words into the prompt only, never into the instruction.

## Right

```php
<?php
function acme_summarize( $text ) {
	if ( ! current_user_can( 'edit_posts' ) ) {
		return new WP_Error( 'acme_forbidden', __( 'You are not allowed to do this.', 'acme' ) );
	}
	if ( ! function_exists( 'wp_ai_client_prompt' ) || ! wp_supports_ai() ) {
		return new WP_Error( 'acme_no_ai', __( 'AI is not available on this site.', 'acme' ) );
	}
	// Every person with edit_posts spends the site's AI access, so the input has a limit.
	$builder = wp_ai_client_prompt( mb_substr( (string) $text, 0, 4000 ) )->using_system_instruction( 'Summarize the text in two sentences.' );
	if ( ! $builder->is_supported_for_text_generation() ) {
		return new WP_Error( 'acme_no_model', __( 'No AI provider is set up for text.', 'acme' ) );
	}
	// The raw text: escape it where it is printed, for example with esc_html().
	return $builder->generate_text();
}
```

## Test

Call the function as a subscriber (`acme_forbidden`), with AI disabled through the `wp_supports_ai` filter (`acme_no_ai`) and on a site without a provider (`acme_no_model`). With a provider set up check that a short text comes back and that a failing provider returns a `WP_Error` and not a fatal error.

## Applies to

Plugins that call a model from PHP. The AI client is in core from 7.0: on older sites the function is missing, so keep the `function_exists()` check. Connecting a provider (keys, settings) is done by a provider plugin and the connectors screen, not in your code.
