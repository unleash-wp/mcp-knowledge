---
slug: hook-conditional-tags-before-query-runs
title: "Conditional tags such as is_single() and is_page() are only reliable once the main query has run"
type: ai-mistake
status: released
wordpress:
  min: "3.1"
source: "https://developer.wordpress.org/themes/classic-themes/basics/conditional-tags/"
summary: "Called on plugins_loaded they warn and return false; called on init they return false because nothing was parsed yet; from the wp hook on they describe the current page."
fix: "Move the check to wp, template_redirect or a template hook, or test the query object that a hook hands you."
aliases: ["is_single not working in init", "is_page returns false", "is_front_page too early", "conditional tags before query", "Conditional query tags do not work before the query is run", "is_singular init", "is_home plugins_loaded"]
updated: 2026-12-20
---

## Why

The conditional tags read the global `$wp_query`. That object is created in `wp-settings.php` after `plugins_loaded`, so on `plugins_loaded` and earlier `is_single()` reports `_doing_it_wrong` ("Conditional query tags do not work before the query is run") and returns false. From `init` the object exists but is empty: the request has not been parsed and the main query has not run, so the tags return false without a message. The page is known from the `wp` action, which fires after `WP::main()` ran the query, and `template_redirect` follows. Hooks that pass a query object (`pre_get_posts`, `the_posts`) give you the answer through its methods.

## Wrong

```php
<?php
add_action( 'init', function () {
	if ( is_singular( 'book' ) ) {
		add_filter( 'body_class', 'acme_book_class' ); // Never added.
	}
} );
```

## Right

```php
<?php
add_action( 'wp', function () {
	if ( is_singular( 'book' ) ) {
		add_filter( 'body_class', 'acme_book_class' );
	}
} );
```

## Test

Request a single book. In the wrong version the filter is not added; in the right one it is. Log `did_action( 'wp' )` in the callback to see whether the hook has fired.

## Applies to

Front end code in plugins and themes; in the admin, use `get_current_screen()` on `current_screen` instead.
