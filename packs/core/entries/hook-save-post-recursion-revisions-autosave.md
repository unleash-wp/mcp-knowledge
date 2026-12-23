---
slug: hook-save-post-recursion-revisions-autosave
title: "save_post fires again for revisions, autosaves and your own wp_update_post call"
type: ai-mistake
status: released
wordpress:
  min: "2.6"
source: "https://developer.wordpress.org/reference/hooks/save_post/"
summary: "wp_update_post() inside a save_post callback fires save_post again and loops; save_post also runs for revisions and autosaves, and for every post type."
fix: "Return early for autosaves and revisions, check the post type and capability, and remove your callback before calling wp_update_post() or write with a direct update."
aliases: ["save_post infinite loop", "save_post wp_update_post", "save_post revision", "DOING_AUTOSAVE", "wp_is_post_revision", "save_post_{$post_type}", "save_post runs twice"]
updated: 2026-12-20
---

## Why

`wp_insert_post()` calls `do_action( 'save_post_{$post->post_type}' )` and then `do_action( 'save_post' )`. `wp_update_post()` goes through the same function, so calling it from a `save_post` callback triggers the hook again, without end if the callback does not stop itself. Saving a post also creates a revision through `wp_insert_post()`, so the hook runs for revisions, and for autosaves in the editor (`DOING_AUTOSAVE` is defined for classic autosave and REST autosave). A callback that writes meta from `$_POST` runs in all these cases. Use the narrow hook `save_post_{$post_type}`, test `wp_is_post_revision()`, `wp_is_post_autosave()` and the capability, and verify a nonce for form data.

## Wrong

```php
<?php
add_action( 'save_post', function ( $post_id ) {
	wp_update_post( array( 'ID' => $post_id, 'post_excerpt' => 'Saved' ) ); // Calls save_post again.
} );
```

## Right

```php
<?php
function acme_on_save( $post_id, $post ) {
	if ( wp_is_post_autosave( $post_id ) || wp_is_post_revision( $post_id ) || ! current_user_can( 'edit_post', $post_id ) ) {
		return;
	}
	remove_action( 'save_post_book', 'acme_on_save', 10 );
	wp_update_post( array( 'ID' => $post_id, 'post_excerpt' => 'Saved' ) );
	add_action( 'save_post_book', 'acme_on_save', 10, 2 );
}
add_action( 'save_post_book', 'acme_on_save', 10, 2 );
```

## Test

Save a book and count calls with a counter: the wrong code runs until PHP hits its limit, the right one runs once. Core: `post.php` lines 5516 and 5527 fire both hooks, `revision.php` line 376 inserts the revision with `wp_insert_post()`.

## Applies to

Callbacks on `save_post`, `save_post_{$post_type}` and `wp_insert_post`.
