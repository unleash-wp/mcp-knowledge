---
slug: author-link-title-attribute
title: "Author link functions: title attributes removed, $use_title_attr, the_author_posts_link arguments"
type: change
status: released
topic: plugin-basics
wordpress:
  min: "7.0"
source: "https://make.wordpress.org/core/2026/05/14/removing-title-attributes-in-author-link-functions/"
summary: "In WordPress 7.0 the Posts by title attribute is gone from the author posts link and wp_list_authors(), and get_the_author_link() and the_author_link() take a $use_title_attr argument to drop the Visit website title."
fix: "Do not depend on title in author link markup; pass false to get_the_author_link() to omit it, and read the title text from the third argument of the_author_posts_link."
aliases: ["get_the_author_link", "the_author_link", "$use_title_attr", "the_author_posts_link", "wp_list_authors title", "Posts by title attribute", "Visit Author's website", "remove title attribute links"]
updated: 2026-12-20
---

## Why

WordPress 7.0 removes title attributes from author links. `get_the_author_link()` and `the_author_link()` get a new `$use_title_attr` parameter; the default keeps the "Visit Author's website" title, `false` leaves it out. The author posts link (`get_the_author_posts_link()` and `the_author_posts_link()`) and `wp_list_authors()` lose the "Posts by" title for good. Tests and CSS that select `a[title^="Posts by"]` stop matching.

The text is not lost. The `the_author_posts_link` filter now gets the link, the author's display name and the former title text as its three arguments; before 7.0 the second and third were empty. A plugin that wants "Posts by Name" as visible link text builds it from those values, and keeps the check for an empty value for older versions.

## Right

```php
<?php
add_filter(
	'the_author_posts_link',
	function ( $link, $author = '', $title = '' ) {
		if ( '' !== $title && '' !== $author ) {
			$link = str_replace( '>' . $author . '</a>', '>' . esc_html( $title ) . '</a>', $link );
		}
		return $link;
	},
	10,
	3
);

echo get_the_author_link( false );
```

## Test

On 7.0 render `the_author_posts_link()` and check that the link has no `title`. With the filter above its text is the former title. Print `get_the_author_link( false )` for an author with a website and confirm that only `href` and `rel` remain. On 6.9 the filter leaves the link unchanged.

## Applies to

Themes and plugins that print or style author links on WordPress 7.0 and later.
