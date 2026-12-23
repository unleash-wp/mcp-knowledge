---
slug: ai-client-tool-loop-with-abilities
title: "Letting a model call abilities with using_abilities() and the function resolver"
type: guide
status: released
wordpress:
  min: "7.0"
source: "https://github.com/WordPress/wordpress-develop/blob/7.2/src/wp-includes/ai-client/class-wp-ai-client-ability-function-resolver.php"
summary: "using_abilities() only tells the model which abilities exist; your code runs the calls with WP_AI_Client_Ability_Function_Resolver, sends the results back and limits the number of turns."
fix: "Give the same short list of abilities to using_abilities() and to the resolver, keep the message history, and stop after a fixed number of turns."
aliases: ["using_abilities", "WP_AI_Client_Ability_Function_Resolver", "function calling abilities", "agent loop", "execute_abilities", "wpab__"]
updated: 2026-12-22
---

## Why

`using_abilities()` turns each ability into a function declaration with a name such as `wpab__acme__search-orders`, together with its description and input schema. Nothing runs by itself. When the model wants a tool, the result holds a function call instead of text, and calling `generate_text()` once does not get you an answer.

Your code asks the resolver whether the message has ability calls, lets `execute_abilities()` run them and sends the whole conversation again. The resolver refuses names that are not in its list, and each ability runs its `permission_callback` for the current user. A callback that asks for a capability therefore refuses a cron job, which has no user. Every turn is a new request that costs money and that carries the whole history, so a loop without a limit can spend a lot. Keep abilities that change data out of the list unless a person confirms the action first.

## Right

```php
<?php
use WordPress\AiClient\Messages\DTO\MessagePart;
use WordPress\AiClient\Messages\DTO\UserMessage;

function acme_ask( string $question ) {
	$tools    = array( 'acme/search-orders' );
	$resolver = new WP_AI_Client_Ability_Function_Resolver( ...$tools );
	$history  = array( new UserMessage( array( new MessagePart( $question ) ) ) );

	for ( $turn = 0; $turn < 4; $turn++ ) {
		$result = wp_ai_client_prompt()
			->with_history( ...$history )
			->using_abilities( ...$tools )
			->using_max_tokens( 1000 )
			->generate_text_result();
		if ( is_wp_error( $result ) ) {
			return $result;
		}
		$message = $result->toMessage();
		if ( ! $resolver->has_ability_calls( $message ) ) {
			return $result->toText();
		}
		$history[] = $message;
		$history[] = $resolver->execute_abilities( $message );
	}
	return new WP_Error( 'acme_too_many_turns', __( 'No answer after several steps.', 'acme' ) );
}
```

## Test

Ask a question that needs the ability and check that it ran once and the answer uses its data. Ask as a user without the right and check that the ability returns an error to the model. Set the limit to 1 and expect `acme_too_many_turns`.

## Applies to

Chat and agent features on WordPress 7.0 and later. The ability itself is registered as usual, with an input schema and a `permission_callback`. `toText()` throws when the last answer holds no text, for example after the token limit.
