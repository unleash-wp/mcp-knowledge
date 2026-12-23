---
slug: classic-theme-get-template-part-args
title: "get_template_part(): pass data with the $args argument, not a global variable"
type: ai-mistake
status: released
wordpress:
  min: "5.5"
source: "https://developer.wordpress.org/reference/functions/get_template_part/"
summary: "A template part loaded with get_template_part() does not see the local variables of the calling file; since 5.5 the third argument arrives in the part as $args."
fix: "Pass an array as the third argument, read it as $args in the part, and call the part without the .php ending."
aliases: ["get_template_part", "template part variables", "$args template part", "set_query_var", "global in template part", "locate_template", "load_template", "template-parts folder", "get_header name"]
updated: 2026-12-20
---

## Why

`get_template_part()` loads the file through `locate_template()`, which runs it inside a function, so variables from `single.php` are not in scope. People work around this with `global`, `set_query_var()` or a custom function. Since WordPress 5.5 the third argument is passed on: the part sees it as `$args` (an array, empty by default). `get_header()`, `get_footer()` and `get_sidebar()` take the same `$args` as their second argument.

The first argument is the slug without `.php`, the second a name for `slug-name.php`; WordPress looks for the named file first and then the plain one. The search checks the child theme before the parent, so a child can replace a part. If no file exists, nothing is loaded and the function returns `false`. The part must escape its input like every template: the array may come from a shortcode or a request.

## Wrong

```php
<?php
// single.php
set_query_var( 'show_date', true );
get_template_part( 'template-parts/post-card' );
// In post-card.php $show_date exists because core extracts the query variables,
// but it stays set for every later template part on the page.
```

## Right

```php
<?php
// single.php
get_template_part(
	'template-parts/post-card',
	'wide',
	array( 'show_date' => true )
);

// template-parts/post-card-wide.php
$show_date = ! empty( $args['show_date'] );
```

## Test

Add the files and open a single post: the date shows only when `show_date` is true. Delete `post-card-wide.php` and check that `post-card.php` is used with the same `$args`. Copy the part to a child theme and check that the child file wins.

## Applies to

Classic themes and hybrid themes on WordPress 5.5 and later. For older versions `$args` is not set.
