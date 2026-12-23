---
slug: core-abilities-content-users-settings
title: "Read posts, users and settings through core/content-query, core/users-query and core/settings-get"
type: guide
status: released
topic: abilities-api
wordpress:
  min: "7.2"
source: "https://make.wordpress.org/core/2026/11/24/core-abilities-for-content-users-and-settings-in-wordpress-7-2/"
summary: "WordPress 7.2 adds three read-only abilities; content and user queries take where, fields and pagination, settings take fields or group, and custom post types and settings appear only with show_in_abilities."
fix: "Run them with wp_get_ability()->execute(), handle a WP_Error, and set show_in_abilities on post types and settings you want to expose, never on secrets."
aliases: ["core/content-query", "core/users-query", "core/settings-get", "wp_get_ability core", "show_in_abilities", "query posts with abilities", "executeAbility", "@wordpress/core-abilities", "ability for AI agent site data"]
updated: 2026-12-20
---

## Why

Instead of writing a REST client or your own query, call a core ability. `core/content-query` and `core/users-query` take `where` (filters), `fields` and `pagination` (`page`, `per_page`, default 10, at most 100). Content needs `where.type`; other content filters are `ids`, `slugs`, `status`, `author` and `parent`, for users `ids`, `slugs`, `usernames`, `roles` and `has_published_posts`. Filters are exact matches, there is no text search, and without `status` only published posts return unless ids or slugs are given. The result is `items` plus `pagination` with `total` and `total_pages`, or a `WP_Error` for bad input or a missing right. What a field shows depends on the user: raw title, excerpt and content only for posts the user can edit, email and roles only for the own account and users they can edit. `core/settings-get` needs `manage_options` and returns name and value pairs, filtered by `fields` or `group`. Only posts, pages and a set of core settings are exposed by default. `show_in_abilities` on `register_post_type()` and `register_setting()` opts in, is false unless set, and is not inherited from `show_in_rest`. Register on `init`. In JavaScript, load `@wordpress/core-abilities`, await its `ready` and call `executeAbility()` from `@wordpress/abilities`.

## Right

```php
<?php
$ability = wp_get_ability( 'core/content-query' );
$result  = $ability ? $ability->execute(
	array(
		'where'      => array( 'type' => 'post', 'status' => array( 'draft' ) ),
		'fields'     => array( 'title', 'date' ),
		'pagination' => array( 'per_page' => 20 ),
	)
) : null;

if ( is_wp_error( $result ) ) {
	return;
}
```

## Test

On 7.2 run the call as an editor and as a subscriber: the editor gets draft items, the subscriber gets an error. Register a post type without `show_in_abilities` and query it: it is not offered.

## Applies to

Plugins, themes and AI integrations on WordPress 7.2 and later. See the `show_in_abilities` security entry before exposing settings.
