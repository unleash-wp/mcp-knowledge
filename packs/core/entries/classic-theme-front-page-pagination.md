---
slug: classic-theme-front-page-pagination
title: "Pagination on a static front page: use the page query variable, not paged"
type: ai-mistake
status: released
wordpress:
  min: "3.0"
source: "https://developer.wordpress.org/themes/classic-themes/basics/the-loop/"
summary: "On a static front page core moves the page number from paged to page, so get_query_var( 'paged' ) is empty there and a custom WP_Query keeps showing the first page."
fix: "Read the page number with get_query_var( 'paged' ) on archives and get_query_var( 'page' ) on the front page, or take whichever is set, and pass it to WP_Query."
aliases: ["get_query_var paged", "get_query_var page", "static front page pagination", "paged empty front page", "front-page.php pagination", "custom loop pagination", "paginate_links", "the_posts_pagination", "max_num_pages"]
updated: 2026-12-20
---

## Why

In `WP_Query::parse_query()` a request for the page set as the front page, with only the variables `page`, `paged`, `preview` or `cpage`, is treated as a page. If `paged` is set, core copies it to `page` and removes `paged`. That is meant for the page break of a long page. So on `/page/2/` of a static front page `get_query_var( 'paged' )` returns an empty string and `get_query_var( 'page' )` returns 2. On the posts index and archives it is the other way round.

A custom `WP_Query` in `front-page.php` that reads only `paged` then always asks for page 1: the links change, the content does not. Read both and use the one that is set. `paginate_links()` returns `null` when there is only one page, so cast it to a string before it goes through `wp_kses_post()`. For links of a custom query give `paginate_links()` the query's `max_num_pages` and a `current` value; `the_posts_pagination()` and `get_the_posts_pagination()` work with the main query only.

## Wrong

```php
<?php
// front-page.php
$paged = get_query_var( 'paged', 1 );
$list  = new WP_Query( array( 'posts_per_page' => 6, 'paged' => $paged ) );
```

## Right

```php
<?php
// front-page.php
$paged = max( 1, (int) get_query_var( 'paged' ), (int) get_query_var( 'page' ) );
$list  = new WP_Query(
	array(
		'posts_per_page' => 6,
		'paged'          => $paged,
	)
);
echo wp_kses_post(
	(string) paginate_links(
		array(
			'total'   => $list->max_num_pages,
			'current' => $paged,
		)
	)
);
wp_reset_postdata();
```

## Test

Set a static page as the front page, create more than six posts and open `/page/2/`: the Right version shows posts 7 and up, the Wrong version the first six again. Check the same code on the posts page, which uses `paged`.

## Applies to

Classic themes with a static front page. The behavior is in `WP_Query::parse_query()` of WordPress 7.2.
