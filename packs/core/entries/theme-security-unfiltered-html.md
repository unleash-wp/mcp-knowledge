---
slug: theme-security-unfiltered-html
title: "unfiltered_html given to a role or kses switched off"
type: ai-mistake
status: released
wordpress: {}
source: "https://developer.wordpress.org/apis/security/user-roles-and-capabilities/"
summary: "Roles without unfiltered_html have their post content cleaned by kses on save. Adding the capability to a role, or removing the kses filters, to make a block or an embed work lets those users save script into pages."
fix: "Leave unfiltered_html to administrators and editors on single sites. Allow the extra tags with wp_kses_allowed_html or the kses_allowed_protocols filters, narrowly, for the context you need."
aliases: ["unfiltered_html", "DISALLOW_UNFILTERED_HTML", "kses_remove_filters", "add_cap unfiltered_html", "wp_kses allowed tags", "allow iframe in posts", "allow script in post content", "kses strips my html", "author can post iframe", "wp_kses_allowed_html filter"]
updated: 2026-12-20
---

## Why

Users with the capability `unfiltered_html` may save any HTML. For everybody else WordPress runs the content through kses when it is saved, which removes script, event attributes and tags that are not on a list. On a single site that capability belongs to administrators and editors; on multisite only to super admins. A common fix for "my iframe or form gets stripped" is `$role->add_cap( 'unfiltered_html' )` for authors or `kses_remove_filters()` in a theme. Both open stored script for every user of that role and for every page that shows the content. The narrower fix is to allow the one tag or attribute that is needed, for the one context, with the `wp_kses_allowed_html` filter or by calling `wp_kses()` with your own list. The constant `DISALLOW_UNFILTERED_HTML` in `wp-config.php` turns the capability off for all users.

## Wrong

```php
<?php
add_action( 'after_switch_theme', function () {
	get_role( 'author' )->add_cap( 'unfiltered_html' );
} );
add_action( 'init', 'kses_remove_filters' );
```

## Right

```php
<?php
add_filter( 'wp_kses_allowed_html', function ( $tags, $context ) {
	if ( 'post' === $context ) {
		$tags['iframe'] = array(
			'src'             => true,
			'width'           => true,
			'height'          => true,
			'title'           => true,
			'allowfullscreen' => true,
		);
	}
	return $tags;
}, 10, 2 );
```

## Test

Log in as an author and save a post that holds a script element. With the capability added the script stays in the post. With the narrow filter it is removed, and the allowed tag stays.

## Applies to

Single sites and multisite, `after_switch_theme`, role setup code and `kses_remove_filters()` calls. Embeds from allowed providers work for authors without this capability through oEmbed and blocks.
