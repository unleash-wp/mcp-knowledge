---
slug: rest-72-revision-meta-comment-status-cors
title: "7.2 revision meta, comment status lists and CORS methods in REST"
type: change
status: released
wordpress:
  min: "7.2"
source: "https://developer.wordpress.org/news/2026/12/whats-new-for-developers-december-2026/"
summary: "From WordPress 7.2 revisions in REST show only meta keys registered with revisions_enabled, the comments status query accepts a list, and rest_allowed_cors_methods sets the methods CORS advertises."
fix: "Register meta that a client must read from revisions with revisions_enabled and show_in_rest, send status as a list, and use rest_allowed_cors_methods for methods beyond the default list."
aliases: ["rest revision meta", "revisions_enabled", "wp_post_revision_meta_keys", "rest_allowed_cors_methods", "Access-Control-Allow-Methods", "comments status array rest", "WP_REST_Revision_Meta_Fields", "revision meta default value"]
updated: 2026-12-20
---

## Why

Three small changes in 7.2 affect clients and plugins that talk to the REST API. First, the revisions and autosaves routes now build their `meta` field with `WP_REST_Revision_Meta_Fields`. Only meta keys registered with `revisions_enabled` (WordPress 6.4, filterable with `wp_post_revision_meta_keys`) appear, since only those values are stored on a revision; before, other registered keys were read from the revision ID, found nothing and showed their default value, which looks like real data. A client that compares a revision with the post must handle missing keys, and a plugin that wants a field in the history screen registers it with `show_in_rest` and `revisions_enabled` together. Second, the `status` query parameter of `GET /wp/v2/comments` is an array of strings; a single value or a comma list still works, and values are cleaned with `sanitize_key()`. Send several statuses as a list. After cleaning, `$request['status']` and the `status` in the `rest_comment_query` arguments are always arrays, so `'hold' === $request['status']` never matches; use `in_array( 'hold', (array) $request['status'], true )`. Third, the methods that CORS preflights advertise come from a fixed list of `OPTIONS`, `GET`, `POST`, `PUT`, `PATCH` and `DELETE`, not from the registered routes. The new filter `rest_allowed_cors_methods` receives the list and the request; a route that accepts another method adds it there, and an empty result omits the header. A callback may receive a string from an earlier callback, so normalize with `wp_parse_list()` first. A value set on the REST response is now the starting list instead of being overwritten. The filter changes only which methods the browser may try: the origin check and permission callbacks stay as they are.

## Right

```php
<?php
register_post_meta(
	'post',
	'acme_subtitle',
	array(
		'type'              => 'string',
		'single'            => true,
		'show_in_rest'      => true,
		'revisions_enabled' => true,
		'sanitize_callback' => 'sanitize_text_field',
	)
);

add_filter(
	'rest_allowed_cors_methods',
	static function ( $methods ) {
		$methods   = wp_parse_list( $methods );
		$methods[] = 'HEAD';
		return $methods;
	}
);
```

## Test

On 7.2 save a post twice with different `acme_subtitle` values and request `/wp/v2/posts/<id>/revisions`: each revision lists the key with its own value. Remove `revisions_enabled` and the key is gone from the revisions. Send an `OPTIONS` request with an `Origin` header and read `Access-Control-Allow-Methods`.

## Applies to

Plugins and API clients on WordPress 7.2 and later. Revision storage of meta works from 6.4; what changed in 7.2 is the REST output of revisions and autosaves, the comments `status` parameter and the CORS filter.
