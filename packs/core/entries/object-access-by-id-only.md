---
slug: object-access-by-id-only
title: "Record read or changed by ID with only a general capability check"
type: security
status: released
wordpress:
  min: "4.7"
source: "https://developer.wordpress.org/reference/functions/current_user_can/"
summary: "A check such as edit_posts says that the user may edit some posts, not this one. If the ID comes from the request, any such user can change another user's record."
fix: "Check the capability on the object, e.g. current_user_can( 'edit_post', $post_id ). For your own tables, compare the stored owner with the current user."
aliases: ["IDOR", "insecure direct object reference", "post_id from request", "change another user's data", "object level authorization", "owner check", "CWE-639", "WooCommerce order by ID", "wc_get_order", "order_id from request", "customer order access", "chat history", "conversation id", "ai assistant data"]
signals:
  - match: '\b(?:wp_update_post|wp_delete_post|wp_trash_post|update_post_meta|delete_post_meta|wp_delete_comment|wp_update_user|wp_delete_user)\s*\([^;]{0,200}?\$_(?:GET|POST|REQUEST)\b'
    class: context
    language: php
    condition: "Does the capability check name this object, as in current_user_can( 'edit_post', $id ), or only a general capability?"
    unless: '\bcurrent_user_can\s*\(\s*[\''"][a-z_]+[\''"]\s*,|\bget_current_user_id\s*\('
    unlessIn: function
updated: 2026-12-20
---

## Why

The ID in a request is chosen by the sender. A capability like `edit_posts` is granted to every author and contributor, so a check against it lets each of them name any post ID. WordPress has meta capabilities for this: `edit_post`, `delete_post`, `read_post` and `edit_user` take the object ID and look at its owner and status, and answer `false` for an ID that does not exist. Data in custom tables has no such mapping, so the code has to compare the stored owner with `get_current_user_id()`. Chat history and AI assistant data are the same case: a `conversation_id` or `thread_id` from the request must match the stored user before messages are returned or the thread continues, and a list query needs `WHERE user_id = %d`. Prompts and answers often hold private text.

## Wrong

```php
<?php
add_action( 'wp_ajax_acme_save_note', 'acme_save_note' );

function acme_save_note() {
	check_ajax_referer( 'acme_save_note' );
	if ( ! current_user_can( 'edit_posts' ) ) {
		wp_send_json_error( null, 403 );
	}
	$post_id = absint( $_POST['post_id'] ?? 0 );
	update_post_meta( $post_id, 'acme_note', sanitize_textarea_field( wp_unslash( $_POST['note'] ?? '' ) ) );
	wp_send_json_success();
}
```

## Right

```php
<?php
add_action( 'wp_ajax_acme_save_note', 'acme_save_note' );

function acme_save_note() {
	check_ajax_referer( 'acme_save_note' );
	$post_id = absint( $_POST['post_id'] ?? 0 );
	if ( ! current_user_can( 'edit_post', $post_id ) ) {
		wp_send_json_error( null, 403 );
	}
	update_post_meta( $post_id, 'acme_note', sanitize_textarea_field( wp_unslash( $_POST['note'] ?? '' ) ) );
	wp_send_json_success();
}
```

## Test

Log in as an author and send the request with the ID of a post that belongs to another author. The wrong version saves the note, the right one answers 403. Repeat with an ID that does not exist and expect 403 as well. Ask for another user's conversation by ID and expect a refusal or an empty result.

## Applies to

AJAX actions, REST callbacks and form handlers that take an ID of a post, user, comment, order or custom record. For REST put the object check in `permission_callback`, which receives the request with the ID.
