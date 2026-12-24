---
slug: post-revision-of-original-missing-after-insert
title: "A post created with wp_insert_post() has no revision of its original text after the first update"
type: ai-mistake
status: released
wordpress: {}
topic: plugin-basics
source: "https://developer.wordpress.org/reference/functions/wp_save_post_revision_on_insert/"
summary: "wp_insert_post() stores no revision, and the first update stores only the new text, so the original cannot be restored."
fix: "Call wp_save_post_revision() right after wp_insert_post() when the first version has to be restorable."
aliases: ["wp_insert_post revision", "original version lost", "first revision missing", "undo imported post", "wp_save_post_revision"]
updated: 2026-12-24
---

## Why

WordPress saves a revision after an update and not after a post is created. Since 6.4 `wp_save_post_revision_on_insert()` does this work, and it returns early when the post is new. The revision that the first `wp_update_post()` creates is a copy of the new text. Code that creates a post, changes it later and promises that the change can be undone through the revisions therefore has nothing to go back to.

## Wrong

```php
<?php
$post_id = wp_insert_post( array(
	'post_title'   => 'Imported page',
	'post_content' => 'original',
	'post_status'  => 'publish',
) );
wp_update_post( array( 'ID' => $post_id, 'post_content' => 'changed' ) );
```

## Right

```php
<?php
$post_id = wp_insert_post( array(
	'post_title'   => 'Imported page',
	'post_content' => 'original',
	'post_status'  => 'publish',
) );
wp_save_post_revision( $post_id );
wp_update_post( array( 'ID' => $post_id, 'post_content' => 'changed' ) );
```

## Test

Read `wp_list_pluck( wp_get_post_revisions( $post_id ), 'post_content' )`. The wrong code gives only `changed`, and the right code gives `changed` and `original`.

## Applies to

Post types that support revisions, on a site where they are not switched off with `WP_POST_REVISIONS`. A post with the status `auto-draft` gets no revision. A limit on revisions deletes the oldest ones first, so the original goes after enough updates, and with a limit of 1 at once.
