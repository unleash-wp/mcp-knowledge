---
slug: hook-author-name-needs-two-filters
title: "Changing the public author name: get_the_author_display_name does not reach feeds and the_author()"
type: ai-mistake
status: released
wordpress: {}
source: "https://developer.wordpress.org/reference/hooks/the_author/"
summary: "A filter on get_the_author_display_name changes the author name in blocks, but the_author() and the feeds still print the stored display name, which can be the login name."
fix: "Filter the_author as well as get_the_author_display_name, or change the display name of the user."
aliases: ["the_author", "get_the_author_display_name", "get_the_author_meta", "dc:creator", "feed shows username", "hide login name", "author name in RSS feed", "display_name equals user_login"]
updated: 2026-12-26
---

## Why

WordPress reads the author name in two ways, and each has its own filter:

- `get_the_author()` and `the_author()` apply `the_author`. The RSS, RDF and Atom feeds use this way, and so do many classic themes.
- `get_the_author_meta( 'display_name' )` applies `get_the_author_display_name`. The block `core/post-author-name` uses this way.

Neither filter runs for the other way. The page can look right while the feed still shows the old name in `dc:creator`. If the display name of a user equals the login name, the feed then tells everybody the login name.

When the name may change everywhere, no filter is needed: a different display name in the user profile covers both ways.

## Wrong

```php
<?php
add_filter( 'get_the_author_display_name', 'mytest_public_author_name' );

function mytest_public_author_name( $name ) {
	return is_admin() && ! wp_doing_ajax() ? $name : get_bloginfo( 'name' );
}
```

## Right

```php
<?php
add_filter( 'get_the_author_display_name', 'mytest_public_author_name' );
add_filter( 'the_author', 'mytest_public_author_name' );

function mytest_public_author_name( $name ) {
	return is_admin() && ! wp_doing_ajax() ? $name : get_bloginfo( 'name' );
}
```

## Test

Publish a post and open `/?feed=rss2`. With Wrong, `dc:creator` still contains the display name of the author. With Right it contains the name of the website.

## Applies to

Author names on pages and in feeds. To hide a login name completely, these places need their own solution, because the two filters do not reach them:

- the address of the author archive, which contains `user_nicename`. WordPress derives it from the login name, and `?author=1` redirects to it
- the REST API with `name` and `slug` under `/wp/v2/users`, and the sitemap of users
- `wp_list_authors()`, the Breadcrumbs block and the document title on the author archive, and `author_name` in oEmbed responses
- the CSS classes from `body_class()` on the author archive and from `comment_class()`, which contain `user_nicename`
- comments, which store their own copy of the name
