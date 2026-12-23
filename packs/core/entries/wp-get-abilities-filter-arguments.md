---
slug: wp-get-abilities-filter-arguments
title: "wp_get_abilities() arguments and filters: category, namespace, meta, callbacks"
type: change
status: released
topic: abilities-api
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/08/05/filtering-registered-abilities-with-wp_get_abilities-in-wordpress-7-1/"
summary: "Since WordPress 7.1 wp_get_abilities() takes category, namespace, meta, item_include_callback and result_callback, and two global filters can change every result, even a call without arguments."
fix: "Pass the arguments instead of looping over the full list, and read the raw registry with WP_Abilities_Registry::get_all_registered() only when no filter must apply."
aliases: ["wp_get_abilities", "wp_get_abilities_item_include", "wp_get_abilities_result", "item_include_callback", "result_callback", "list abilities by namespace", "filter abilities by category", "rest_abilities_collection_params", "get_all_registered"]
updated: 2026-12-20
---

## Why

Until 7.0 `wp_get_abilities()` returned the whole registry and callers filtered it by hand. In 7.1 it accepts an `$args` array. `category` is one exact slug. `namespace` is the part before the slash and matches whole namespaces only, so `acme` does not match `acme-extra/...`. `meta` is a list of keys and values that must all be present; scalars compare strictly, so `true` does not match `1`, and nested arrays work. All arguments combine with AND. `item_include_callback` receives each `WP_Ability` that passed and returns a boolean. `result_callback` receives the whole array once, for sorting or slicing; keep the array keys if later code needs the names. WordPress 7.2 adds `has_required_capabilities`.

Two filters run after these, for every caller: `wp_get_abilities_item_include` per ability and `wp_get_abilities_result` on the final array. They also run for a call without arguments, so a plain `wp_get_abilities()` is no longer the raw list. `WP_Abilities_Registry::get_instance()->get_all_registered()` skips all of it.

The REST list at `/wp-json/wp-abilities/v1/abilities` uses the same function and accepts `category`, `namespace` and `meta[...]` in the query string; it always adds `show_in_rest` itself. Query strings are text, so a custom boolean or number in `meta` only matches after you declare its type with the `rest_abilities_collection_params` filter. The `readonly`, `destructive` and `idempotent` annotations are already typed.

Listing is not authorization. An ability that shows up here may still refuse the current user.

## Right

```php
<?php
$acme_abilities = wp_get_abilities(
	array(
		'namespace'       => 'acme',
		'meta'            => array( 'public' => true ),
		'result_callback' => static function ( array $abilities ) {
			uasort(
				$abilities,
				static function ( WP_Ability $a, WP_Ability $b ) {
					return strcasecmp( $a->get_label(), $b->get_label() );
				}
			);
			return $abilities;
		},
	)
);
```

## Test

Register `acme/a` as public and `acme-extra/b` as public: the call above returns only `acme/a`. Hook `wp_get_abilities_result` to return an empty array: even `wp_get_abilities()` without arguments then returns nothing, while `get_all_registered()` still lists everything.

## Applies to

Plugins and integrations that list or expose abilities on WordPress 7.1 and later. On older versions the `$args` value is ignored and the full list comes back.
