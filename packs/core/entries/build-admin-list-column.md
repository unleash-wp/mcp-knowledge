---
slug: build-admin-list-column
title: "How to add a custom column to an admin list"
type: guide
status: released
wordpress:
  min: "5.0"
source: "https://developer.wordpress.org/reference/hooks/manage_post_type_posts_columns/"
summary: "Add the column with manage_{post_type}_posts_columns, print each cell with manage_{post_type}_posts_custom_column, escape the output, and make it sortable with a pre_get_posts rule."
fix: "Use the two column hooks for your post type, escape every cell with esc_html(), and set meta_key and orderby in pre_get_posts for sorting."
aliases: ["custom column", "admin column", "posts list column", "list table column", "add column to posts table", "manage_posts_columns", "sortable column", "show meta in list", "column in admin list", "admin list table"]
updated: 2026-12-20
---

## Why

Two hooks do the work for a post type: `manage_{post_type}_posts_columns` adds the heading and `manage_{post_type}_posts_custom_column` prints one cell. The cell content is stored data, so escape it: `esc_html()` for text, `esc_url()` for links. For sorting, add the column key in `manage_edit-{post_type}_sortable_columns` and translate the sort in `pre_get_posts`, only in the admin and only for the main query. Compare `orderby` with `===`: a request that sends an array for `orderby` then does no harm. Sorting by a meta key alone (`meta_key`) drops every post that has no such meta, so sort through a named clause in an OR `meta_query`, which keeps them in the list.

## Right

```php
<?php
add_filter(
	'manage_book_posts_columns',
	function ( $columns ) {
		$columns['acme_rating'] = __( 'Rating', 'acme' );
		return $columns;
	}
);

add_action(
	'manage_book_posts_custom_column',
	function ( $column, $post_id ) {
		if ( 'acme_rating' === $column ) {
			echo esc_html( get_post_meta( $post_id, 'acme_rating', true ) );
		}
	},
	10,
	2
);

add_filter(
	'manage_edit-book_sortable_columns',
	function ( $columns ) {
		$columns['acme_rating'] = 'acme_rating';
		return $columns;
	}
);

add_action(
	'pre_get_posts',
	function ( $query ) {
		if ( is_admin() && $query->is_main_query() && 'book' === $query->get( 'post_type' ) && 'acme_rating' === $query->get( 'orderby' ) ) {
			// OR over EXISTS and NOT EXISTS keeps posts without a rating in the list.
			$query->set(
				'meta_query',
				array(
					'relation'    => 'OR',
					'acme_rating' => array(
						'key'     => 'acme_rating',
						'compare' => 'EXISTS',
						'type'    => 'NUMERIC',
					),
					array(
						'key'     => 'acme_rating',
						'compare' => 'NOT EXISTS',
					),
				)
			);
			$query->set( 'orderby', 'acme_rating' );
		}
	}
);
```

## Test

Open the list screen of the post type: the column shows with the heading. Click it: the order changes and the address shows `orderby=acme_rating`. Store `<b>x</b>` as the meta value: the cell must show it as text. Open the list with `orderby[]=x`: no error. A book without a rating must stay in the list when you sort.

## Applies to

List screens of posts, pages and custom post types. Users use `manage_users_columns` and `manage_users_custom_column`, taxonomies use `manage_edit-{taxonomy}_columns`. The post type in the hook name must match the registered slug.
