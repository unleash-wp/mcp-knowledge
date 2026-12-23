---
slug: security-release-7-1-1-7-1-5-fields-that-move-a-record
title: "Changing who owns a record or where it sits needs its own capability check"
type: ai-mistake
status: released
wordpress: {}
source: "https://wordpress.org/news/2026/09/wordpress-7-1-1-maintenance-and-security-release/"
summary: "Releases 7.1.1, 7.1.3 and 7.1.5 fixed cases where a user who may edit a record could also change its owner, parent or stickiness: a post overwrite, a comment parent, a sticky flag, an author assignment. Fields that move a record are checked on their own."
fix: "Check edit_post or edit_comment for the record, and an extra capability for the field: edit_others_posts to assign an author, publish_posts and edit_others_posts to make a post sticky."
aliases: ["post_author change", "assign author capability", "sticky post capability", "comment parent reparent", "post_parent from request", "overwrite post by id", "edit_others_posts", "ownership change check", "privilege escalation post fields"]
updated: 2026-12-20
---

## Why

A check that the user may edit the record does not cover every field in the request. If the same request can set `post_author`, `post_parent`, `comment_parent` or the sticky flag, each of these moves the record somewhere the user may not reach: into another author's name, under a parent they may not touch, or to the top of the home page. The REST API of core asks `edit_others_posts` when the author is somebody else, and both `edit_others_posts` and `publish_posts` for the sticky flag. A handler of your own must ask the same. When the ID of the record is taken from the request, check the capability for that ID with `current_user_can( 'edit_post', $id )`, not the general `edit_posts`.

## Wrong

```php
<?php
add_action( 'wp_ajax_acme_save', function () {
	if ( ! current_user_can( 'edit_posts' ) ) {
		wp_send_json_error( null, 403 );
	}
	wp_update_post( array(
		'ID'          => absint( $_POST['id'] ),
		'post_author' => absint( $_POST['author'] ),
		'post_parent' => absint( $_POST['parent'] ),
	) );
	wp_send_json_success();
} );
```

## Right

```php
<?php
add_action( 'wp_ajax_acme_save', function () {
	check_ajax_referer( 'acme_save' );
	$id     = absint( $_POST['id'] ?? 0 );
	$author = absint( $_POST['author'] ?? 0 );
	if ( ! current_user_can( 'edit_post', $id ) ) {
		wp_send_json_error( null, 403 );
	}
	$args = array( 'ID' => $id );
	if ( $author && get_current_user_id() !== $author ) {
		if ( ! current_user_can( 'edit_others_posts' ) ) {
			wp_send_json_error( null, 403 );
		}
		$args['post_author'] = $author;
	}
	wp_update_post( $args );
	wp_send_json_success();
} );
```

## Test

Log in as a contributor, send the request with the ID of a post by another user and then with your own post and an author ID of somebody else. The wrong version accepts both. The right version refuses both.

## Applies to

AJAX handlers, REST routes and admin actions that take an ID and fields from the request. Core fixed its own handlers in the releases named above.
