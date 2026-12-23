---
slug: notify-post-author-filter-final-word
title: "notify_post_author: __return_true now also mails for unapproved comments"
type: change
status: released
topic: plugin-basics
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/08/05/the-notify_post_author-filter-now-has-the-final-say-on-post-author-notifications/"
summary: "Since WordPress 7.1 wp_new_comment_notify_postauthor() checks the approval status before the notify_post_author filter, passes a strict boolean, and uses the filter result as final, so a true result mails the author for held, spam and trashed comments too."
fix: "In a callback that returns true, check that comment_approved is '1' first, and compare the incoming value with true or false, not with a string."
aliases: ["notify_post_author", "wp_new_comment_notify_postauthor", "comment notification spam", "comments_notify option", "wp_notes_notify", "notify post author filter __return_true", "comment moderation email author"]
updated: 2026-12-20
---

## Why

Before 7.1 the default given to `notify_post_author` came only from the `comments_notify` option (or `wp_notes_notify` for notes), and the approval status was checked after the filter. A callback could not force a mail for an unapproved comment, and the default was wrongly `true` for held comments.

Now the approval status is part of the default. The default is `false` for comments that are not approved (held, spam or trashed), follows `comments_notify` for approved comments, and follows `wp_notes_notify` for notes whatever their status. The value is always a real boolean, where the raw option string `'1'` used to leak through. A return value of `true` sends the mail. An unknown comment ID returns `false` before the filter runs.

A site that used `__return_true` to force author mails will now mail the author for every spam comment too. Add the approval check to keep the old result. Callbacks that only return `false` are not affected.

## Wrong

```php
<?php
add_filter( 'notify_post_author', '__return_true' );
```

## Right

```php
<?php
add_filter(
	'notify_post_author',
	static function ( $maybe_notify, $comment_id ) {
		$comment = get_comment( $comment_id );
		if ( $comment && '1' === $comment->comment_approved ) {
			return true;
		}
		return $maybe_notify;
	},
	10,
	2
);
```

## Test

On 7.1 submit a comment that lands in moderation or spam. The wrong version sends an author mail; the right version sends none until the comment is approved.

## Applies to

Sites and plugins that filter `notify_post_author` on WordPress 7.1 and later.
