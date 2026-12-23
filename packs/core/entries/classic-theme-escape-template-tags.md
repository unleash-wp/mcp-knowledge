---
slug: classic-theme-escape-template-tags
title: "Classic theme output: the_title() in an attribute, get_permalink() and other tags that do not escape"
type: ai-mistake
status: released
wordpress:
  min: "2.8"
source: "https://developer.wordpress.org/apis/security/escaping-data/"
summary: "the_permalink() escapes with esc_url() and the_title_attribute() with esc_attr(), but the_title(), get_the_title(), get_permalink(), get_the_author() and most get_* tags return raw values that must be escaped at the place they are printed."
fix: "Use the_title_attribute() inside attributes, esc_url( get_permalink() ) for links, esc_html() for text from get_* functions, and wp_kses_post() only for content that may hold markup."
aliases: ["the_title attribute", "the_title_attribute", "esc_url get_permalink", "esc_html get_the_title", "the_permalink escaping", "get_the_author escape", "get_the_title raw", "template tag escaping", "esc_attr title", "title attribute quotes"]
updated: 2026-12-20
---

## Why

Template tags come in two kinds. The `the_*` functions print, and some of them escape: in the 7.2 source `the_permalink()` runs `esc_url()` on its output and `the_title_attribute()` runs `esc_attr()` after `strip_tags()`. `the_title()` and `get_the_title()` do not: they apply the `the_title` filter and give back the stored title, which can hold quotes, `&` and tags that the author was allowed to save. Written inside `title="..."` or `aria-label="..."` such a title can carry markup into the attribute, and a title that holds a straight double quote after the filters have run can end the attribute early. The `get_*` functions return values and leave all escaping to the caller, including `get_permalink()`, and `get_the_author()`.

The rule for themes is to escape late, at the point of output, with the function for that place: `esc_html()` for text, `esc_attr()` for attributes, `esc_url()` for URLs, `wp_kses_post()` for stored markup. Escaping an already escaped value twice shows `&amp;` on the page, so do not wrap `the_permalink()` or `the_title_attribute()` again.

## Wrong

```php
<?php
?>
<a href="<?php echo get_permalink(); ?>" title="<?php the_title(); ?>">
	<?php echo get_the_author(); ?>
</a>
```

## Right

```php
<?php
?>
<a href="<?php echo esc_url( get_permalink() ); ?>" title="<?php the_title_attribute(); ?>">
	<?php echo esc_html( get_the_author() ); ?>
</a>
```

## Test

Create a post whose title is `Say <b>hi</b> now` with an administrator account (or through WP-CLI). Open the Wrong template and look at the source: the `title` attribute holds the raw `<b>` tags. In the Right template the attribute holds only the plain text. Note that `wptexturize` already turns plain quotes in a title into character references, so a title with only quotes does not show the difference.

## Applies to

Classic theme templates and any plugin that prints post data in PHP, on all versions.
