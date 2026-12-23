---
slug: ability-service-over-rest-delegation
title: "Ability that runs the plugin's own REST route"
type: guide
status: released
wordpress:
  min: "6.9"
source: "https://developer.wordpress.org/reference/functions/rest_do_request/"
summary: "An ability that calls its own REST route through rest_do_request() inherits every side effect of that route, so put the logic in a shared service that the route, the ability and the screens all call."
fix: "Extract the operation into a function or class and call it from the REST handler and from the ability callback."
aliases: ["rest_do_request", "WP_REST_Request ability", "shared service", "duplicate logic", "delegate to REST", "service class"]
updated: 2026-12-20
---

## Why

`rest_do_request()` dispatches through the whole route: its `permission_callback`, its handler and everything the handler does for REST traffic, such as usage metrics, audit entries, emails and custom actions. Agent calls then inflate dashboards and trigger notifications meant for the screen. The first call in a request also builds the REST server and fires `rest_api_init`, which is slow in CLI and cron. Re-implementing the logic instead drifts from the screen over time. A shared service avoids both.

## Wrong

```php
<?php
'execute_callback' => function ( $input ) {
	$request  = new WP_REST_Request( 'POST', '/acme/v1/orders/' . $input['id'] . '/refund' );
	$response = rest_do_request( $request );
	return $response->is_error() ? $response->as_error() : $response->get_data();
},
```

## Right

```php
<?php
'execute_callback' => function ( $input ) {
	return Acme_Orders::refund( (int) $input['id'] );
},
```

## Test

Run the ability with usage logging and mail capture on and confirm that only the intended effects happen. Change the service and check that the REST route, the screen and the ability all show the change.

## Applies to

Abilities that mirror an operation the plugin already has behind a REST route. The ability's own `permission_callback` must carry the check that the route had, because the route's check no longer runs. Delegating to the route is acceptable for a pure read without side effects that runs mostly inside REST requests.
