---
slug: build-rest-route
title: "How to add a custom REST API endpoint"
type: guide
status: released
wordpress:
  min: "5.5"
source: "https://developer.wordpress.org/rest-api/extending-the-rest-api/adding-custom-endpoints/"
summary: "Register the route on rest_api_init with a permission_callback and typed args; core validates and sanitizes the arguments before your callback runs."
fix: "Call register_rest_route() on rest_api_init with methods, callback, a real permission_callback and args that declare type and limits."
aliases: ["custom endpoint", "rest endpoint", "rest route", "api endpoint", "return json", "json api", "register_rest_route", "add api route", "custom rest api endpoint that returns json", "rest api"]
updated: 2026-12-20
---

## Why

Hook `register_rest_route()` to `rest_api_init`. Since 5.5 a missing `permission_callback` triggers a notice, and `__return_true` makes the route public: use it only when anyone may call it. Declare each argument with `type`, `required` and limits such as `maxLength`: without a `sanitize_callback`, core runs `rest_parse_request_arg()`, which validates against the schema and rejects arrays sent for a string with a 400 answer. Do not set `sanitize_callback` to a plain function, because that replaces the schema check. Return `WP_REST_Response` or `WP_Error` with a status, never `echo` and `die`. Return dates as ISO 8601 with an offset, for example `wp_date( 'c', $timestamp )`; `mysql2date()` reads its input as site time, so it shifts a UTC value from the database.

## Right

```php
<?php
add_action(
	'rest_api_init',
	function () {
		register_rest_route(
			'acme/v1',
			'/messages',
			array(
				'methods'             => WP_REST_Server::CREATABLE,
				'callback'            => 'acme_create_message',
				'permission_callback' => static function () {
					return current_user_can( 'edit_posts' );
				},
				'args'                => array(
					'text' => array(
						'type'      => 'string',
						'required'  => true,
						'minLength' => 1,
						'maxLength' => 500,
					),
				),
			)
		);

		// Open to visitors: validation, a rate limit and a honeypot field stand in for the login.
		register_rest_route(
			'acme/v1',
			'/contact',
			array(
				'methods'             => WP_REST_Server::CREATABLE,
				'callback'            => 'acme_contact',
				'permission_callback' => '__return_true',
				'args'                => array(
					'text'    => array(
						'type'      => 'string',
						'required'  => true,
						'minLength' => 1,
						'maxLength' => 500,
					),
					'website' => array(
						'type'      => 'string',
						'maxLength' => 200,
					),
				),
			)
		);
	}
);

function acme_create_message( WP_REST_Request $request ) {
	$id = acme_store_message( sanitize_text_field( $request['text'] ) );
	if ( ! $id ) {
		return new WP_Error( 'acme_not_saved', __( 'The message could not be saved.', 'acme' ), array( 'status' => 500 ) );
	}
	return new WP_REST_Response( array( 'id' => $id ), 201 );
}

function acme_contact( WP_REST_Request $request ) {
	$ip  = isset( $_SERVER['REMOTE_ADDR'] ) ? sanitize_text_field( wp_unslash( $_SERVER['REMOTE_ADDR'] ) ) : '';
	$key = 'acme_rate_' . md5( $ip );
	if ( ! empty( $request['website'] ) || get_transient( $key ) ) {
		return new WP_Error( 'acme_rejected', __( 'The message was not accepted.', 'acme' ), array( 'status' => 429 ) );
	}
	set_transient( $key, 1, MINUTE_IN_SECONDS );
	if ( ! acme_store_message( sanitize_text_field( $request['text'] ) ) ) {
		return new WP_Error( 'acme_not_saved', __( 'The message could not be saved.', 'acme' ), array( 'status' => 500 ) );
	}
	return new WP_REST_Response( array( 'sent' => true ), 201 );
}
```

## Test

Call `/messages` logged out (401), as a user without the capability (403), with `text[]=x` and with 501 characters (both 400). The success case must answer 201. Call `/contact` twice within a minute and once with `website` filled: 201, then 429 twice. Behind a proxy `REMOTE_ADDR` is the proxy, so read the forwarded address only from a proxy you trust. The transient slows senders down, it is no guarantee: two requests at the same moment both pass.

## Applies to

Routes in plugins and themes. For routes that edit posts check the capability for that post, for example `current_user_can( 'edit_post', $request['id'] )`. Cookie logins need the `X-WP-Nonce` header, which `wp.apiFetch` adds. A public route may write only to its own storage. Return an array, not `null`: for `null` the answer has no body and `response.json()` throws.
