---
slug: security-release-7-0-3-7-1-5-private-content-in-public-output
title: "Public lists that include private, pending or password protected content"
type: ai-mistake
status: released
wordpress: {}
source: "https://wordpress.org/news/2026/10/wordpress-7-1-3-maintenance-and-security-release/"
summary: "Releases 7.0.3, 7.1.3 and 7.1.5 closed leaks where a public list showed comments of password protected or private posts, private taxonomy terms, draft slugs and user email addresses. A query for a public list must filter by visibility, since get_comments() defaults to every status."
fix: "Ask only for approved comments on published posts, skip posts that need a password, check is_taxonomy_viewable() for terms, and show email addresses only to users who may manage them."
aliases: ["latest comments private post", "get_comments status approve", "post_password_required comments", "private taxonomy rest", "user email in rest", "draft slug disclosure", "information disclosure listing", "is_taxonomy_viewable", "public query visibility", "comments of unpublished posts"]
updated: 2026-12-20
---

## Why

The fixes share one cause: a list written for the public front end asked the database for everything and trusted the caller. A comment query with no `status` returns approved and held comments, and with no `post_status` it also returns comments on drafts, private posts and posts with a password. A REST or block endpoint that lists terms returns terms of taxonomies that are not public unless it checks. A comments or users answer that carries `comment_author_email` or `user_email` gives addresses to everyone who can read the list. The rule for your own endpoint is to name what is public: approved comments, `publish` posts, taxonomies for which `is_taxonomy_viewable()` is true, and a password check for each post with `post_password_required()`.

## Wrong

```php
<?php
function acme_latest_comments() {
	$out = '';
	foreach ( get_comments( array( 'number' => 5 ) ) as $comment ) {
		$out .= '<li>' . esc_html( $comment->comment_content ) . ' (' . esc_html( $comment->comment_author_email ) . ')</li>';
	}
	return '<ul>' . $out . '</ul>';
}
```

## Right

```php
<?php
function acme_latest_comments() {
	$out      = '';
	$comments = get_comments( array( 'number' => 5, 'status' => 'approve', 'post_status' => 'publish' ) );
	foreach ( $comments as $comment ) {
		if ( post_password_required( (int) $comment->comment_post_ID ) ) {
			continue;
		}
		$out .= '<li>' . esc_html( $comment->comment_content ) . '</li>';
	}
	return '<ul>' . $out . '</ul>';
}
```

## Test

Add an approved comment to a password protected post and a held comment to a draft, then view the list logged out. The wrong version shows both and the address. The right version shows neither.

## Applies to

Blocks, shortcodes, widgets, REST routes and AJAX handlers that list comments, posts, terms or users to visitors. Password protected post titles and excerpts need the same check.
