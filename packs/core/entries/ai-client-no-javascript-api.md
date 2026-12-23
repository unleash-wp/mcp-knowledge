---
slug: ai-client-no-javascript-api
title: "Calling the AI client from JavaScript"
type: ai-mistake
status: released
wordpress:
  min: "7.0"
source: "https://make.wordpress.org/core/2026/03/24/introducing-the-ai-client-in-wordpress-7-0/"
summary: "Core has no JavaScript function for prompts such as wp.ai or wp.aiClient, and a browser must never call a provider with the key; the AI client is used from PHP behind your own REST route."
fix: "Register one REST route per feature, check the capability there, call wp_ai_client_prompt() in PHP and fetch the route with apiFetch()."
aliases: ["wp.aiClient", "wp.ai.prompt", "ai client javascript", "call ai from the block editor", "useAI hook", "prompt from react"]
updated: 2026-12-22
---

## Why

Code that was written from memory often calls a global such as `wp.ai` or imports a package for prompts. Core up to 7.2 has neither. The other shortcut, a `fetch()` to the address of a provider, needs the key in the browser, where every visitor of that screen can read it.

Write a REST route that does one job. Let the browser send only the data of that job, such as a post ID, and build the prompt on the server. A route that accepts a free prompt is a public way to spend the site's AI budget for whoever may call it. A `WP_Error` from the AI client carries an HTTP status, so you can return it as it is.

## Wrong

```php
<?php
// Prints the provider key into the page.
add_action(
	'admin_enqueue_scripts',
	function () {
		wp_localize_script( 'wp-api-fetch', 'acmeAi', array( 'key' => get_option( 'connectors_ai_openai_api_key' ) ) );
	}
);
```

## Right

```php
<?php
add_action(
	'rest_api_init',
	function () {
		register_rest_route(
			'acme/v1',
			'/summary/(?P<id>\d+)',
			array(
				'methods'             => WP_REST_Server::CREATABLE,
				'permission_callback' => function ( WP_REST_Request $request ) {
					return current_user_can( 'edit_post', (int) $request['id'] );
				},
				'callback'            => function ( WP_REST_Request $request ) {
					$text = wp_strip_all_tags( get_post_field( 'post_content', (int) $request['id'] ) );
					return rest_ensure_response(
						wp_ai_client_prompt( 'Summarize: ' . mb_substr( $text, 0, 4000 ) )->generate_text()
					);
				},
			)
		);
	}
);
```

## Test

In the browser console `wp.aiClient` is undefined on a plain 7.0 site. Call the route with `wp.apiFetch()` as an editor and get text back. Call it for a post you may not edit and get status 403.

## Applies to

Editor sidebars, blocks and admin screens on WordPress 7.0 and later. A browser package that offers such a global comes from a plugin and is not there on other sites.
