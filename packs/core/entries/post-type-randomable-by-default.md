---
slug: post-type-randomable-by-default
title: "A post type with an archive can be reached at /random/ unless randomable is false"
type: change
status: released
wordpress:
  min: "7.2"
source: "https://developer.wordpress.org/reference/functions/register_post_type/"
summary: "WordPress 7.2 adds /random/ URLs that redirect to a random published post; the new randomable argument defaults to true for post types that are publicly queryable and have an archive."
fix: "Set randomable to false when registering a post type with an archive whose entries must not be found by chance, and flush rewrite rules after changing it."
aliases: ["randomable", "/random/ url", "random post redirect", "wp_enable_random_content_redirect", "random content redirect", "register_post_type randomable", "wp_is_random_content_redirect_enabled", "random archive", "unlisted post type"]
updated: 2026-12-26
---

## Why

In 7.2 a request to `/random/` redirects to a randomly chosen published post, `/random/{post-type-slug}/` to one of that post type, and similar URLs exist for a category, a term or an author. Which post types take part is set by the new `randomable` argument of `register_post_type()`. Unless you set it, it is true for a post type that is `publicly_queryable` and has an archive (`has_archive`); the built-in post type `post` is randomable, `page` and `attachment` are not. Core selects only published posts without a password, but a custom post type with an archive may hold entries that are public yet not meant to be found by browsing, such as offers for one buyer or landing pages shared by link; after the update they can be drawn at random. Rewrite rules are only added for randomable types, so changing the argument or the filter `wp_enable_random_content_redirect` (default true, turns the whole feature off) needs the rewrite rules flushed. A page published at the random base takes precedence over the `/random/` rule. The pick goes through the main query, so your `pre_get_posts` callbacks for that archive also apply; to change only random requests, test `wp_is_random_content_query( $query )` first.

## Wrong

```php
<?php
add_action( 'init', 'acme_register_offer' );

function acme_register_offer() {
	register_post_type(
		'acme_offer',
		array(
			'public'      => true,
			'has_archive' => true,
			'label'       => __( 'Offers', 'acme' ),
		)
	);
}
```

## Right

```php
<?php
add_action( 'init', 'acme_register_offer' );

function acme_register_offer() {
	register_post_type(
		'acme_offer',
		array(
			'public'      => true,
			'has_archive' => true,
			'randomable'  => false,
			'label'       => __( 'Offers', 'acme' ),
		)
	);
}
```

## Test

On 7.2 flush the permalinks and open `/random/acme_offer/` (use the archive slug of the type). The wrong version redirects to one offer; the right one gives a 404.

## Applies to

Plugins and themes that register post types with an archive, on WordPress 7.2 and later. Older versions ignore the argument.
