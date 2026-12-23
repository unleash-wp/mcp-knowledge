---
slug: build-ability
title: "How to register an ability and run it"
type: guide
status: released
wordpress:
  min: "6.9"
source: "https://developer.wordpress.org/reference/functions/wp_register_ability/"
summary: "Register a category on wp_abilities_api_categories_init and the ability on wp_abilities_api_init, with schemas and a permission check; run it with wp_get_ability()->execute() and handle WP_Error."
fix: "Register the category, then the ability with label, description, category, input_schema, execute_callback and permission_callback; call execute() and test is_wp_error()."
aliases: ["register ability", "abilities api", "wp_register_ability", "execute ability", "ability category", "ability for ai agents", "mcp ability", "wp_get_ability", "run an ability", "expose function to ai"]
updated: 2026-12-20
---

## Why

An ability is a named action with a schema that other code, the REST API or an AI agent can call. Register on the two actions and nowhere else: the category on `wp_abilities_api_categories_init`, the ability on `wp_abilities_api_init`. A custom category must exist before the ability that uses it. Name it `vendor/action`. Required are `label`, `description`, `category`, `execute_callback`, and either a `permission_callback` or `required_capabilities` (7.2). The `permission_callback` receives the input, so check what the person may do with this record. `execute()` prepares the input, checks permission, runs the callback and validates the output; it returns the result or a `WP_Error`, for example `ability_invalid_permissions` for a person without rights. Set all three annotations to what the callback really does. An ability is private by default: `show_in_rest` opens the REST routes and `mcp.public` the MCP adapter (7.1 and later: `meta.public` does both). Expose only what you want agents to run, because anyone who passes the permission callback can. The root `default` lets a call without input pass the schema.

## Right

```php
<?php
add_action(
	'wp_abilities_api_categories_init',
	function () {
		wp_register_ability_category(
			'acme',
			array(
				'label'       => __( 'Acme', 'acme' ),
				'description' => __( 'Acme tools.', 'acme' ),
			)
		);
	}
);

add_action(
	'wp_abilities_api_init',
	function () {
		wp_register_ability(
			'acme/count-books',
			array(
				'label'               => __( 'Count books', 'acme' ),
				'description'         => __( 'Returns the number of books with a status.', 'acme' ),
				'category'            => 'acme',
				'input_schema'        => array(
					'type'                 => 'object',
					'properties'           => array(
						'status' => array(
							'type' => 'string',
							'enum' => array( 'publish', 'draft' ),
						),
					),
					'additionalProperties' => false,
					'default'              => array(),
				),
				'output_schema'       => array( 'type' => 'integer' ),
				'execute_callback'    => static function ( $input ) {
					$status = isset( $input['status'] ) ? $input['status'] : 'publish';
					return (int) wp_count_posts( 'book' )->$status;
				},
				'permission_callback' => static function () {
					return current_user_can( 'edit_posts' );
				},
				'meta'                => array(
					'annotations'  => array(
						'readonly'    => true,
						'destructive' => false,
						'idempotent'  => true,
					),
					// Only because every editor may read this count: it opens the REST and MCP routes.
					'show_in_rest' => true,
					'mcp'          => array( 'public' => true ),
				),
			)
		);
	}
);

// Run it, in code that runs after init.
$acme_ability = function_exists( 'wp_get_ability' ) ? wp_get_ability( 'acme/count-books' ) : null;
$acme_result  = $acme_ability ? $acme_ability->execute( array( 'status' => 'draft' ) ) : null;
```

## Test

Call `execute()` without input and with `array( 'status' => 'draft' )` as an editor (a number comes back), as a subscriber (`WP_Error` with `ability_invalid_permissions`) and with `array( 'status' => 'trash' )` (`WP_Error` for invalid input). Register the ability from `init`: it must return `null` and log a notice.

## Applies to

Plugins that offer functions to the REST API, MCP or AI agents. The Abilities API exists from 6.9: guard `wp_get_ability()` with `function_exists()` where older sites matter, the registration actions simply never fire there. See the entries on ability names, schemas and permission callbacks for the pitfalls.
