---
slug: ai-client-camelcase-skips-ai-switch
title: "AI client called with generateText() or AiClient::prompt() instead of generate_text()"
type: ai-mistake
status: released
wordpress:
  min: "7.0"
source: "https://github.com/WordPress/wordpress-develop/blob/7.2/src/wp-includes/ai-client/class-wp-ai-client-prompt-builder.php"
summary: "On the WordPress prompt builder only the snake_case names run the wp_supports_ai() and wp_ai_client_prevent_prompt checks and return a WP_Error, so generateText() and AiClient::prompt() skip both."
fix: "Start with wp_ai_client_prompt() and write every builder method in snake_case, above all generate_text() and the is_supported_* checks."
aliases: ["generateText", "AiClient::prompt", "camelCase ai client", "wp_ai_client_prevent_prompt ignored", "WP_AI_SUPPORT ignored", "ai disabled but still runs"]
updated: 2026-12-22
---

## Why

`wp_ai_client_prompt()` returns a WordPress wrapper around the builder of the PHP AI Client. The wrapper turns `generate_text` into `generateText` and passes the call on. Before that it looks the name up in a list of snake_case method names. Only for a name on that list does it ask `wp_supports_ai()` and the `wp_ai_client_prevent_prompt` filter, and only for those names does it turn an exception into a `WP_Error`.

A camelCase call such as `generateText()` is passed on as well, so the code seems to work. It is not on the list, so a site that switched AI off with `WP_AI_SUPPORT`, or a plugin that blocks prompts for some users, is ignored. When the request fails you get the builder object back instead of a `WP_Error`, and `is_wp_error()` says everything is fine. The SDK class `AiClient::prompt()` leaves the wrapper out altogether: no WordPress checks, no `WP_Error`, and exceptions that you have to catch yourself.

## Wrong

```php
<?php
use WordPress\AiClient\AiClient;

$text  = wp_ai_client_prompt( 'Name three kinds of bread.' )->generateText();
$other = AiClient::prompt( 'Name three kinds of bread.' )->generateText();
```

## Right

```php
<?php
$text = wp_ai_client_prompt( 'Name three kinds of bread.' )->generate_text();
if ( is_wp_error( $text ) ) {
	return $text;
}
```

## Test

Add a filter `wp_ai_client_prevent_prompt` that returns true. With the Wrong code a configured site still sends the request. With the Right code `$text` is a `WP_Error` with the code `prompt_prevented` and no request leaves the site.

## Applies to

Every plugin and theme that uses the AI client on WordPress 7.0 and later. The embedding builder of 7.2 is the same kind of wrapper, so write `generate_embedding()` and `is_supported()` there too.
