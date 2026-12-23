---
slug: rest-args-without-limits
title: "REST route arguments without type, maximum, maxLength, enum or maxItems, on an endpoint anyone can call"
type: security
status: released
topic: rest-api
wordpress: {}
source: "https://developer.wordpress.org/rest-api/extending-the-rest-api/adding-custom-endpoints/"
summary: "An argument without a schema accepts any value: per_page=100000 loads every row, a huge search string or a long ids array makes a heavy query, and an unlisted orderby reaches the database. A public route needs bounds."
fix: "Declare type plus minimum, maximum, maxLength, enum and maxItems for every argument, use the validated value only, and cache or limit a public route that does expensive work."
aliases: ["per_page maximum", "REST args schema", "rest_validate_value_from_schema", "unbounded per_page", "orderby enum", "maxItems ids", "denial of service rest", "expensive public endpoint", "validate_callback", "rest_validate_request_arg", "CWE-770", "CWE-400"]
updated: 2026-12-20
---

## Why

Core checks route arguments against the schema in `args` (`rest_validate_request_arg()`, `rest_validate_value_from_schema()`). An argument without `type` and limits is not checked, so the caller decides how much work the route does. Core's own collections cap `per_page` at 100; a custom route must do the same.

Watch for `per_page` without `maximum`, text or array arguments without a bound that reach `LIKE`, a loop or a request, and `orderby` without `enum`. On a public route (`__return_true`) also cache the result or limit calls: see `login-or-code-check-without-attempt-limit`, `build-rest-route` and `rest-open-permission`.

## Wrong

```php
<?php
register_rest_route(
	'acme/v1',
	'/items',
	array(
		'methods'             => 'GET',
		'permission_callback' => '__return_true',
		'callback'            => 'acme_items',
		'args'                => array(
			'per_page' => array( 'default' => 20 ),
			'orderby'  => array( 'default' => 'date' ),
			'search'   => array(),
		),
	)
);
```

## Right

```php
<?php
register_rest_route(
	'acme/v1',
	'/items',
	array(
		'methods'             => 'GET',
		'permission_callback' => '__return_true', // Public on purpose.
		'callback'            => 'acme_items',
		'args'                => array(
			'per_page' => array(
				'type'    => 'integer',
				'default' => 20,
				'minimum' => 1,
				'maximum' => 100,
			),
			'orderby'  => array(
				'type'    => 'string',
				'default' => 'date',
				'enum'    => array( 'date', 'title' ),
			),
			'search'   => array(
				'type'      => 'string',
				'maxLength' => 100,
			),
			'ids'      => array(
				'type'     => 'array',
				'items'    => array( 'type' => 'integer' ),
				'maxItems' => 50,
			),
		),
	)
);
```

## Test

Call the route with `per_page=100000`, `per_page=0`, `orderby=author`, a search of 5000 characters and 51 ids: each gets a 400 answer from core before the callback runs. A call with `per_page=100` works. Test in a script with `rest_validate_value_from_schema()` against each argument's schema.

## Applies to

Every route with arguments, most of all public ones, and REST fields and abilities with an input schema. Set the limits by what the page needs, not by what the database can take. A custom `sanitize_callback` replaces the schema check (core defaults to `rest_parse_request_arg()` only when none is set), so it must check the bounds itself; `validate_callback` runs in addition. Escape search text with `$wpdb->esc_like()` before a `LIKE`. Also keep the work behind a request small: `no_found_rows` where the total is not needed, and a transient for results that all visitors share.
