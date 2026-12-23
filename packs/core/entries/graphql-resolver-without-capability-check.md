---
slug: graphql-resolver-without-capability-check
title: "WPGraphQL field or mutation of your own that resolves without a capability check"
type: security
status: released
topic: permissions
wordpress: {}
source: "https://www.wpgraphql.com/docs/security/"
summary: "A field or mutation added with register_graphql_field() or register_graphql_mutation() runs for everyone who can reach /graphql, because WPGraphQL leaves authorization to the code you write."
fix: "Call current_user_can() for the specific post or object inside the resolver and mutateAndGetPayload, throw a UserError when it fails, and read nothing before the check."
aliases: ["WPGraphQL", "register_graphql_field", "register_graphql_mutation", "mutateAndGetPayload", "GraphQL resolver permission", "GraphQL private post meta", "GraphQL introspection", "GraphQL UserError", "GraphQL draft posts", "graphql authorization", "CWE-862"]
updated: 2026-12-20
---

## Why

WPGraphQL's own types go through a model layer that hides drafts, private posts and fields such as a user's email from requests that may not see them. The documentation says authorization is left to the application layer: a field or mutation you register yourself runs for logged-out visitors too, and a resolver that calls `get_post()`, `get_post_meta()` or `get_option()` for an ID from the query skips that layer. Public introspection is off by default, but a schema that is hidden is not access control: debug mode makes it readable for visitors, and logged-in users can always read it. Cookie requests without a nonce are treated as guests; that does not replace a capability check.

## Wrong

```php
<?php
add_action(
	'graphql_register_types',
	static function () {
		register_graphql_mutation(
			'acmeUpdateNote',
			array(
				'inputFields'         => array(
					'postId' => array( 'type' => array( 'non_null' => 'Int' ) ),
					'note'   => array( 'type' => 'String' ),
				),
				'outputFields'        => array( 'ok' => array( 'type' => 'Boolean' ) ),
				'mutateAndGetPayload' => static function ( $input ) {
					update_post_meta( $input['postId'], 'acme_internal_note', $input['note'] );
					return array( 'ok' => true );
				},
			)
		);
	}
);
```

## Right

```php
<?php
add_action(
	'graphql_register_types',
	static function () {
		register_graphql_mutation(
			'acmeUpdateNote',
			array(
				'inputFields'         => array(
					'postId' => array( 'type' => array( 'non_null' => 'Int' ) ),
					'note'   => array( 'type' => 'String' ),
				),
				'outputFields'        => array( 'ok' => array( 'type' => 'Boolean' ) ),
				'mutateAndGetPayload' => static function ( $input ) {
					$post_id = absint( $input['postId'] );
					if ( ! current_user_can( 'edit_post', $post_id ) ) {
						throw new \GraphQL\Error\UserError( esc_html__( 'You are not allowed to change this note.', 'acme' ) );
					}
					update_post_meta( $post_id, 'acme_internal_note', sanitize_textarea_field( (string) $input['note'] ) );
					return array( 'ok' => true );
				},
			)
		);
	}
);
```

## Test

As a logged-out visitor and as a subscriber, call the mutation with the ID of a post: each gets the `UserError` text and the meta stays unchanged. As an editor of that post it works. Do the same for every field that reads meta or options, with the ID of a private post.

## Applies to

Fields, connections and mutations that a plugin registers for WPGraphQL. A field resolver gets the same check: `edit_post` for private notes, `read_post` for content that follows post status. Query depth and page size limits are separate settings in the WPGraphQL documentation.
