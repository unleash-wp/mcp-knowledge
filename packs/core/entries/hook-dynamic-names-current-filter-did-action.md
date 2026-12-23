---
slug: hook-dynamic-names-current-filter-did-action
title: "Dynamic hook names and the helpers current_filter, doing_action and did_action"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/reference/functions/current_filter/"
summary: "Many core hooks build their name from a value, such as save_post_{$post_type}; the helpers tell which hook is running and how often one fired."
fix: "Hook the dynamic name for the value you need, use current_filter() when one callback serves several hooks, and use did_action() for how many times a hook fired."
aliases: ["dynamic hook name", "save_post_{$post_type}", "current_filter", "current_action", "doing_action", "did_action", "created_{$taxonomy}", "manage_{$post_type}_posts_columns"]
updated: 2026-12-20
---

## Why

A dynamic hook is a normal hook whose name is built at run time. Core fires `save_post_{$post->post_type}`, `created_{$taxonomy}`, `edited_{$taxonomy}`, `manage_{$post_type}_posts_columns`, `update_option_{$option}` and `pre_option_{$option}`, among others. Hook the exact name you need instead of the generic hook with an `if`, which is cheaper and clearer. The generic form also exists for some of them (`save_post`). When one function serves several hooks, `current_filter()` (or `current_action()`) returns the hook that is running. `doing_action( 'init' )` is true while that hook runs, and `did_action( 'init' )` returns how many times it has fired, so 0 means it has not yet. These helpers read the global list, so they cost almost nothing. `did_action()` counts actions only; `did_filter()` (6.1 and later) counts how often a filter ran, and `doing_filter()` tells whether one is running now. `has_filter()` only says whether a callback is attached.

## Wrong

```php
<?php
add_action( 'save_post', function ( $post_id, $post ) {
	if ( 'book' !== $post->post_type ) {
		return;
	}
	acme_index( $post_id );
}, 10, 2 );
```

## Right

```php
<?php
add_action( 'save_post_book', 'acme_index' );

add_action( 'created_genre', 'acme_log_term' );
add_action( 'edited_genre', 'acme_log_term' );

function acme_log_term( $term_id ) {
	error_log( current_action() . ' ' . $term_id );
}
```

## Test

Save a book, then a page. `acme_index()` runs only for the book. In a check with core `plugin.php`, `current_filter()` returned the running hook name, `doing_action()` was true inside it, and `did_action()` was 2 after two calls.

## Applies to

Hooks listed in the reference with a variable in braces in their name.
