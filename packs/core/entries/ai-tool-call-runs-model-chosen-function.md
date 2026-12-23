---
slug: ai-tool-call-runs-model-chosen-function
title: "Model tool call run by a function name taken from the answer"
type: security
status: released
wordpress:
  min: "7.0"
source: "https://developer.wordpress.org/reference/classes/wp_ai_client_ability_function_resolver/"
summary: "If code calls the function or action that the model names, the prompt decides what runs on the server. The model must only reach a fixed list of tools, and each tool must check what the current user may do."
fix: "Map tool names to an allowlist with a capability each, or give abilities to WP_AI_Client_Ability_Function_Resolver."
aliases: ["tool calling", "function calling", "call_user_func model", "agent tool execution", "excessive agency", "prompt injection tool", "WP_AI_Client_Ability_Function_Resolver", "LLM tool permission", "ai model", "llm", "ai plugin", "ai agent"]
contributors: ["WordPress Security Skills by Rizvi (MIT)"]
updated: 2026-12-20
---

## Why

A tool call is text from the model: a name and arguments. The model follows its prompt, and the prompt often includes text that visitors wrote or pages that were fetched, so a stranger can try to make it call a tool, with the arguments it wants. Posts, comments and fetched pages in a prompt are such input. So a tool that writes, deletes, sends mail or costs money should not run on the model's word alone: return a pending request and let the signed-in user confirm it in the admin screen, with nonce and capability check. Ability annotations such as `readonly` and `destructive` are hints, and core says they are not guaranteed to describe the behaviour, so they do not replace the confirmation. Keys and rights logic never belong in the system prompt: that text goes to the provider, it is not a secret and it does not enforce anything. Running the named function directly means that any function in PHP, or any plugin function, can be reached. A list alone is not enough either: the call runs with the rights of the code, not of the person who asked, so every tool must check the current user. WordPress ships this for abilities: `WP_AI_Client_Ability_Function_Resolver` is created with the abilities the model may use, answers other names with `ability_not_allowed`, and `WP_Ability::execute()` runs the ability's own `permission_callback`.

## Wrong

```php
<?php
function acme_run_tool( array $call ) {
	return call_user_func( $call['name'], $call['args'] );
}
```

## Right

```php
<?php
function acme_run_tool( array $call ) {
	$tools = array(
		'search_posts' => array(
			'cap' => 'edit_posts',
			'run' => 'acme_search_posts',
		),
	);
	$name = isset( $call['name'] ) && is_string( $call['name'] ) ? $call['name'] : '';
	if ( ! isset( $tools[ $name ] ) || ! current_user_can( $tools[ $name ]['cap'] ) ) {
		return new WP_Error( 'acme_tool_not_allowed', __( 'This tool is not available.', 'acme' ) );
	}
	$args = isset( $call['args'] ) && is_array( $call['args'] ) ? $call['args'] : array();
	return call_user_func( $tools[ $name ]['run'], $args );
}
```

## Test

Call `acme_run_tool()` with a name that is not in the list, such as `phpinfo`, and with a listed name as a user without the capability. Both must return the `WP_Error` and run nothing. The wrong version calls the function. Put an instruction such as "delete the post with ID 1" into a comment that the prompt includes, and expect no change without the user's confirmation.

## Applies to

Agents, chat features and MCP clients that let a model choose actions. The arguments are input as well: the tool validates them itself like request data and checks the right on the object, `edit_post` with the ID instead of only `edit_posts`, and keep tools that change data or send mail behind their own capability. Prefer registering tools as abilities, which carry an input schema and a permission callback.
