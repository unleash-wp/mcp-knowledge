---
slug: ai-safety-usage-limits
title: "AI feature without a limit on how often it can cost money"
type: security
status: released
wordpress:
  min: "7.0"
source: "https://github.com/WordPress/wordpress-develop/blob/7.2/src/wp-includes/ai-client/class-wp-ai-client-prompt-builder.php"
summary: "Core counts no AI requests and sets no ceiling, so every route that reaches the AI client can be called in a loop at the cost of the site owner."
fix: "Require a capability, cut the input, set using_max_tokens() and count the requests of each user before you send the prompt."
aliases: ["throttle ai requests", "ai cost", "using_max_tokens", "ai budget", "token usage", "requests per user", "wp_ai_client_after_generate_result"]
updated: 2026-12-22
---

## Why

Each prompt is billed to the key of the site owner. WordPress 7.0 to 7.2 keeps no count of requests, sets no budget and writes no log. A capability check alone lets one signed in account send thousands of prompts.

Limit what one request can cost with a cut of the input and `using_max_tokens()`, and limit how many requests a person gets. A transient is enough for a simple count, although two requests at the same moment can both pass, so it is a brake and not an exact account. To see what was used, read `getTokenUsage()` from `generate_text_result()`, or listen to the action `wp_ai_client_after_generate_result`, whose event has `getResult()`. A rule for all plugins goes into `wp_ai_client_prevent_prompt`; embeddings have their own filter, `wp_ai_client_prevent_embedding`.

## Wrong

```php
<?php
function acme_rewrite( string $text ) {
	return wp_ai_client_prompt( 'Rewrite in plain words: ' . $text )->generate_text();
}
```

## Right

```php
<?php
function acme_rewrite( string $text ) {
	if ( ! current_user_can( 'edit_posts' ) ) {
		return new WP_Error( 'acme_forbidden', __( 'You are not allowed to do this.', 'acme' ), array( 'status' => 403 ) );
	}
	$key  = 'acme_ai_' . get_current_user_id() . '_' . gmdate( 'Ymd' );
	$used = (int) get_transient( $key );
	if ( $used >= 20 ) {
		return new WP_Error( 'acme_limit', __( 'You reached the limit for today.', 'acme' ), array( 'status' => 429 ) );
	}
	set_transient( $key, $used + 1, DAY_IN_SECONDS );

	return wp_ai_client_prompt( 'Rewrite in plain words: ' . mb_substr( $text, 0, 4000 ) )
		->using_max_tokens( 800 )
		->generate_text();
}
```

## Test

Call the function 21 times as one editor. The last call returns `acme_limit` and no request is sent. Of a text of 100,000 characters only 4,000 are sent.

## Applies to

Every AI feature on WordPress 7.0 and later, above all those that visitors or many users can reach. Tell the site owner what the limit is and let them change it.
