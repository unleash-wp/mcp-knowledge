---
slug: ability-check-record-access-in-execute
title: "Ability that checks access only before it runs"
type: security
status: released
wordpress:
  min: "6.9"
source: "https://developer.wordpress.org/reference/functions/current_user_can/"
summary: "The permission callback is a preflight for the whole ability; what each returned record may show to this user must be decided again while the callback runs."
fix: "Check current_user_can() per record and per field inside the execute callback, and answer missing and forbidden records the same way."
aliases: ["per record permission", "object level authorization", "IDOR", "read_post", "private posts ability"]
updated: 2026-12-20
---

## Why

A query ability may pass a preflight such as `edit_posts` and still match records the caller must not see: private posts of other authors, drafts, or fields of other users. The permission callback cannot know the result yet. If the callback returns everything the query matched, one allowed user reads all of it. When the existence of a record is sensitive, a 403 for forbidden records and a 404 for missing ones lets callers probe which IDs exist, and error messages and error data must not carry protected values.

## Wrong

```php
<?php
function acme_query_notes( $input ) {
	$notes = get_posts( array( 'post_type' => 'acme_note', 'post_status' => 'any', 'numberposts' => 50 ) );
	return array( 'items' => wp_list_pluck( $notes, 'post_title', 'ID' ) );
}
```

## Right

```php
<?php
function acme_query_notes( $input ) {
	$notes = get_posts( array( 'post_type' => 'acme_note', 'post_status' => 'any', 'numberposts' => 50 ) );
	$notes = array_filter( $notes, function ( $note ) {
		return current_user_can( 'read_post', $note->ID );
	} );
	return array( 'items' => wp_list_pluck( $notes, 'post_title', 'ID' ) );
}
```

## Test

Create notes owned by two users, one of them private. Run the ability as the second user and confirm that the private note of the first is absent. Request the forbidden ID directly and compare the answer with a missing ID.

## Applies to

Query and lookup abilities that return objects owned by different users or with different visibility.
