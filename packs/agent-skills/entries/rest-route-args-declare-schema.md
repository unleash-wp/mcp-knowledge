---
slug: rest-route-args-declare-schema
title: "REST route reads parameters it never declared"
type: guide
status: released
wordpress:
  min: "4.7"
source: "https://developer.wordpress.org/rest-api/extending-the-rest-api/adding-custom-endpoints/"
summary: "Only parameters listed in a route's args are validated and sanitized, so every value the callback reads must be declared there with a type and limits."
fix: "Declare each parameter in args with type, required or default, and bounds, then read it with $request->get_param()."
aliases: ["REST args", "Endpoint Parameter", "get_param", "required parameter", "default value", "validate request"]
updated: 2026-12-20
---

## Why

WordPress validates and sanitizes a request only for the keys listed in the `args` of the endpoint. A parameter that the callback reads with `$request->get_param()` but that is not declared arrives as sent: a string where a number is expected, an array, or a value far outside the useful range. The same list drives `required`, `default` and the schema shown for `OPTIONS` requests, so an undeclared parameter is also invisible to clients.

## Wrong

```php
<?php
register_rest_route( 'acme/v1', '/items', array(
	'methods'             => 'GET',
	'callback'            => function ( $request ) {
		return acme_get_items( $request->get_param( 'limit' ) );
	},
	'permission_callback' => static function () {
		return current_user_can( 'read' );
	},
) );
```

## Right

```php
<?php
register_rest_route( 'acme/v1', '/items', array(
	'methods'             => 'GET',
	'callback'            => function ( $request ) {
		return acme_get_items( $request['limit'] );
	},
	'permission_callback' => static function () {
		return current_user_can( 'read' );
	},
	'args'                => array(
		'limit' => array(
			'type'    => 'integer',
			'default' => 20,
			'minimum' => 1,
			'maximum' => 100,
		),
	),
) );
```

## Test

Request the route with `limit=abc` and with `limit=500`. Both must answer 400 with `rest_invalid_param`. A request without `limit` must reach the callback with 20.

## Applies to

Every route that reads query, body or URL parameters. A route that takes no input needs no `args`.
