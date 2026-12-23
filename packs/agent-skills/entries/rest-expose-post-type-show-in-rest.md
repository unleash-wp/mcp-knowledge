---
slug: rest-expose-post-type-show-in-rest
title: "Custom post type or taxonomy without show_in_rest"
type: guide
status: released
wordpress:
  min: "4.7"
source: "https://developer.wordpress.org/reference/functions/register_post_type/"
summary: "A post type or taxonomy registered without show_in_rest has no wp/v2 route and the block editor does not load for it."
fix: "Set show_in_rest to true, add rest_base when the route should differ, or enable it for foreign types with register_post_type_args."
aliases: ["show_in_rest", "rest_base", "rest_controller_class", "CPT REST API", "Block Editor CPT", "register_post_type_args"]
updated: 2026-12-20
---

## Why

`show_in_rest` defaults to false. The post type then gets no route under `wp/v2`, and the editor falls back to the classic screen because the block editor reads and saves through REST. Taxonomies behave the same: without the flag the terms panel is missing in the editor. `rest_base` sets the route segment, and `rest_controller_class` swaps the controller, which must extend `WP_REST_Controller`.

## Wrong

```php
<?php
register_post_type( 'acme_book', array(
	'public'   => true,
	'supports' => array( 'title', 'editor' ),
) );
```

## Right

```php
<?php
register_post_type( 'acme_book', array(
	'public'       => true,
	'show_in_rest' => true,
	'rest_base'    => 'books',
	'supports'     => array( 'title', 'editor', 'custom-fields' ),
) );
```

## Test

Request `/wp-json/wp/v2/books` and expect 200 with a list. Open the post type in wp-admin and confirm that the block editor loads.

## Applies to

Post types and taxonomies owned by the plugin. For types registered elsewhere, hook the `register_post_type_args` or `register_taxonomy_args` filter and set the flag there.
