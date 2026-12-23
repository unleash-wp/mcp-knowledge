---
slug: security-release-7-0-3-7-1-5-stored-xss-in-block-values
title: "Stored XSS from values that look harmless: date formats, file names, logins and term names"
type: ai-mistake
status: released
wordpress: {}
source: "https://wordpress.org/news/2026/08/wordpress-7-0-3-release/"
summary: "WordPress 6.8.3, 6.9.2, 7.0.3, 7.1.4 and 7.1.5 closed stored XSS in places that printed a value the author thought safe: a date format, a media file name, a user login, a term name, a block attribute. The result of a formatting function is not safe HTML."
fix: "Escape the final string for the place where it is printed: esc_html() around wp_date(), esc_attr() in attributes, esc_url() in links. Do this even for values that are not typed as free text."
aliases: ["stored xss block", "date format xss", "wp_date escape", "file name xss", "user login xss", "Comment Date block", "Post Date block", "esc_html wp_date", "xss in dynamic block", "contributor xss", "block attribute escape", "category name xss"]
updated: 2026-12-20
---

## Why

The security releases listed here fixed stored cross-site scripting in blocks and screens of core: the Post Content, Post Date, Comment Date, Categories, Playlist, image and comment pagination blocks, nav menus, user logins, privacy request screens and the file name of a media item that is converted to a File block. The shape is the same each time. A value that comes from a contributor or a stored record is formatted or joined into markup and printed without a last escape, because the author trusted its type: "it is only a date format" or "it is only a file name". A date format may contain backslash escaped characters, a file name may contain angle brackets and a login may contain quotes. A formatting function returns text that is correct for dates, not safe for HTML. Escape at the moment of output, with the function for that place.

## Wrong

```php
<?php
function acme_render_date( $attributes ) {
	$format = $attributes['format'] ?? 'F j, Y';
	return '<time>' . wp_date( $format ) . '</time>'
		. '<span class="by">' . get_the_author_meta( 'user_login' ) . '</span>';
}
```

## Right

```php
<?php
function acme_render_date( $attributes ) {
	$format = $attributes['format'] ?? 'F j, Y';
	return '<time>' . esc_html( wp_date( $format ) ) . '</time>'
		. '<span class="by">' . esc_html( get_the_author_meta( 'user_login' ) ) . '</span>';
}
```

## Test

Save a Date block whose format attribute holds a backslash escaped angle bracket and view the page source. The wrong version prints the bracket as markup. The right version prints `&lt;`.

## Applies to

Dynamic block render callbacks, shortcodes, admin list columns and widgets that print dates, names, file names, logins or term names. Fixed in core in the releases named above; own code keeps the risk.
