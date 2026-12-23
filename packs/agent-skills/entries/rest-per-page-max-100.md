---
slug: rest-per-page-max-100
title: "Collection route without an upper limit for per_page"
type: guide
status: released
wordpress:
  min: "4.7"
source: "https://developer.wordpress.org/rest-api/using-the-rest-api/pagination/"
summary: "Core collections cap per_page at 100; a custom list route needs the same maximum or one request can load the whole table."
fix: "Declare per_page with minimum 1, maximum 100 and a default, and send X-WP-Total and X-WP-TotalPages."
aliases: ["per_page", "per_page 500", "per_page limit", "pagination", "X-WP-Total", "X-WP-TotalPages", "page size", "get_collection_params"]
updated: 2026-12-20
---

## Why

Core list endpoints declare `per_page` as an integer from 1 to 100 with a default of 10. A custom route that passes the value straight into a query lets a client ask for 100000 rows, which exhausts memory and database time for a single request. Clients also need the headers `X-WP-Total` and `X-WP-TotalPages` to page through the result without guessing.

## Wrong

```php
<?php
register_rest_route( 'acme/v1', '/items', array(
	'methods'             => 'GET',
	'callback'            => function ( $request ) {
		return acme_query_items( $request['per_page'] );
	},
	'permission_callback' => static function () {
		return current_user_can( 'read' );
	},
	'args'                => array(
		'per_page' => array(
			'type'    => 'integer',
			'default' => 10,
		),
	),
) );
```

## Right

```php
<?php
register_rest_route( 'acme/v1', '/items', array(
	'methods'             => 'GET',
	'callback'            => function ( $request ) {
		$per_page = (int) $request['per_page'];
		list( $items, $total ) = acme_query_items( $per_page );
		$response = rest_ensure_response( $items );
		$response->header( 'X-WP-Total', (int) $total );
		$response->header( 'X-WP-TotalPages', (int) ceil( $total / $per_page ) );
		return $response;
	},
	'permission_callback' => static function () {
		return current_user_can( 'read' );
	},
	'args'                => array(
		'per_page' => array(
			'type'              => 'integer',
			'default'           => 10,
			'minimum'           => 1,
			'maximum'           => 100,
			'sanitize_callback' => 'absint',
			'validate_callback' => 'rest_validate_request_arg',
		),
	),
) );
```

## Test

Request the route with `per_page=1000` and expect 400 with `rest_invalid_param`. Request a valid page and confirm that both total headers are present.

## Applies to

Custom routes that return lists, and controllers that extend `WP_REST_Controller` and can start from its `get_collection_params()`.
