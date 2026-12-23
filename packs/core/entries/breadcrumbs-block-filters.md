---
slug: breadcrumbs-block-filters
title: "Breadcrumbs block: change the trail with block_core_breadcrumbs_items"
type: change
status: released
topic: create-blocks
wordpress:
  min: "7.0"
source: "https://make.wordpress.org/core/2026/03/04/breadcrumb-block-filters/"
summary: "The core Breadcrumbs block has two filters: block_core_breadcrumbs_items edits the final list of label and url items, block_core_breadcrumbs_post_type_settings picks the taxonomy and term used for a post's trail."
fix: "Filter block_core_breadcrumbs_items to add, remove or change items; return a taxonomy and term from block_core_breadcrumbs_post_type_settings to choose the trail for posts."
aliases: ["core/breadcrumbs", "breadcrumb block", "block_core_breadcrumbs_items", "block_core_breadcrumbs_post_type_settings", "breadcrumb trail filter", "breadcrumbs taxonomy", "add breadcrumb item"]
updated: 2026-12-20
---

## Why

WordPress 7.0 ships a Breadcrumbs block that builds the trail from the current view.

`block_core_breadcrumbs_items` receives the array of items just before rendering. Each item has a `label`, an optional `url`, and an optional `allow_html`. With `allow_html` true the label goes through `wp_kses_post()`; otherwise it is escaped with `esc_html()`, so a label with markup shows as text.

`block_core_breadcrumbs_post_type_settings` decides which taxonomy and term form the trail for a post. It runs for non-hierarchical post types, and for hierarchical ones only when the block setting to prefer taxonomy terms is on. The arguments are an empty `$settings` array, the post type and the post ID. Return `taxonomy` and optionally `term` (a slug). If the taxonomy does not exist or has no terms for the post, core uses the first taxonomy that has terms; a term that is not assigned falls back to the first term. A trail built from parent pages is not affected.

## Right

```php
<?php
add_filter(
	'block_core_breadcrumbs_items',
	function ( $items ) {
		// Insert after the first item, which is Home.
		array_splice(
			$items,
			1,
			0,
			array(
				array(
					'label' => __( 'Shop', 'acme' ),
					'url'   => home_url( '/shop/' ),
				),
			)
		);
		return $items;
	}
);

add_filter(
	'block_core_breadcrumbs_post_type_settings',
	function ( $settings, $post_type ) {
		if ( 'product' === $post_type ) {
			$settings['taxonomy'] = 'product_cat';
		}
		return $settings;
	},
	10,
	2
);
```

## Test

Place the Breadcrumbs block in a header template part and open a product: the trail reads Home, Shop and then uses the product category. Remove the category from the product and check that the trail still renders.

## Applies to

Block themes and plugins on WordPress 7.0 and later that add or reshape breadcrumbs.
