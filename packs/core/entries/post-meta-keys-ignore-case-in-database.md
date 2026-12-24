---
slug: post-meta-keys-ignore-case-in-database
title: "Two post meta keys that differ only in upper and lower case overwrite each other"
type: ai-mistake
status: released
wordpress: {}
topic: database
source: "https://github.com/WordPress/wordpress-develop/blob/trunk/src/wp-includes/meta.php"
summary: "With the usual database collation, update_post_meta() treats Notes and notes as the same key, while get_post_meta() treats them as two."
fix: "Use the result of sanitize_key() as the meta key and refuse one that is already taken, so that case and accents make no difference."
aliases: ["meta key case sensitive", "meta_key collation", "utf8mb4_unicode_520_ci", "get_post_meta empty after update", "duplicate meta key uppercase"]
updated: 2026-12-24
---

## Why

`update_post_meta()` looks for an existing row with `WHERE meta_key = %s`. The collations that WordPress normally uses end in `_ci`, which means that the database ignores case, so the row of `Notes` is found for `notes` and its value is replaced. `get_post_meta()` reads from a PHP array in the cache, where the two names are different. The same collations also treat `cafe` and `café` as equal. The value lands under the old spelling, and reading the new spelling gives nothing.

## Wrong

```php
<?php
update_post_meta( $post_id, 'Notes', 'first' );
update_post_meta( $post_id, 'notes', 'second' );
echo get_post_meta( $post_id, 'notes', true ); // Empty. "Notes" now holds "second".
```

## Right

```php
<?php
update_post_meta( $post_id, 'my_plugin_notes', 'first' );
update_post_meta( $post_id, 'my_plugin_editor_notes', 'second' );
echo get_post_meta( $post_id, 'my_plugin_editor_notes', true ); // second
```

## Test

Run the wrong code on a new post and look at the `postmeta` table. For the two keys it has one row, `Notes` with the value `second`. The right code leaves two rows.

## Applies to

Post, term, user and comment meta in a database with a collation that ends in `_ci`. When users can name their own fields, run each name through `sanitize_key()`, which leaves only lowercase ASCII letters, digits, `_` and `-`. Use the result as the meta key, and refuse a result that is empty or already taken. `strtolower()` is not enough, because it leaves accents as they are.
