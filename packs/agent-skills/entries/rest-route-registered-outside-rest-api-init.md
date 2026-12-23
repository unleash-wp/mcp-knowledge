---
slug: rest-route-registered-outside-rest-api-init
title: "Custom REST route registered outside rest_api_init"
type: guide
status: released
wordpress:
  min: "5.1"
source: "https://developer.wordpress.org/reference/functions/register_rest_route/"
summary: "Registering a route before rest_api_init raises a notice and builds the REST server early on every request; hook register_rest_route() to rest_api_init."
fix: "Call register_rest_route() inside a rest_api_init callback."
aliases: ["rest_api_init", "register_rest_route init", "rest_route", "REST 404", "Permalinks REST", "route not found"]
updated: 2026-12-20
---

## Why

Since WordPress 5.1 `register_rest_route()` called before `rest_api_init`, for example on `init`, raises a `_doing_it_wrong()` notice. The call still registers the route, but it asks for the REST server, which then fires `rest_api_init` early, so every page load pays for building the server and other plugins register their routes too soon. Routes belong on `rest_api_init`. A route that answers 404 has other usual causes: the file that registers it is never loaded, the namespace or route has a typo, or the site uses plain permalinks, where `/wp-json/` is not routed and the route answers at `/?rest_route=/acme/v1/items`.

## Wrong

```php
<?php
add_action( 'init', function () {
	register_rest_route( 'acme/v1', '/items', array(
		'methods'             => 'GET',
		'callback'            => 'acme_get_items',
		'permission_callback' => static function () {
			return current_user_can( 'read' );
		},
	) );
} );
```

## Right

```php
<?php
add_action( 'rest_api_init', function () {
	register_rest_route( 'acme/v1', '/items', array(
		'methods'             => 'GET',
		'callback'            => 'acme_get_items',
		'permission_callback' => static function () {
			return current_user_can( 'read' );
		},
	) );
} );
```

## Test

With debugging on, load a page and expect no notice that REST routes must be registered on `rest_api_init`. Open `/wp-json/` and look for the namespace in the `namespaces` list; if it is missing, request `/?rest_route=/acme/v1/items` and check the permalink settings.

## Applies to

All plugins and themes that add routes, on WordPress 5.1 and later. A route that is public on purpose may use an open permission callback; writes always need a capability check, see rest-open-permission.
