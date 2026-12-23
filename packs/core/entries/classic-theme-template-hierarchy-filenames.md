---
slug: classic-theme-template-hierarchy-filenames
title: "Classic theme template file with the wrong name, so WordPress never loads it"
type: ai-mistake
status: released
wordpress:
  min: "1.5"
source: "https://developer.wordpress.org/themes/classic-themes/basics/template-hierarchy/"
summary: "WordPress picks a template by fixed file names; blog.php, posts.php or single-post-type.php are never chosen, while front-page.php, home.php, page-{slug}.php, single-{post_type}.php and archive-{post_type}.php are."
fix: "Name the file after the hierarchy, and remember that home.php is the blog posts index and front-page.php is the site front page."
aliases: ["template hierarchy", "front-page.php", "home.php", "page-{slug}.php", "single-{post_type}.php", "archive-{post_type}.php", "category-{slug}.php", "taxonomy template", "index.php fallback", "Template Name header", "template not used"]
updated: 2026-12-20
---

## Why

Core builds a list of file names for the current request and loads the first one that exists, ending at `index.php`. A file with another name is not used unless a page picks it as a page template. Names that people expect to work and that do not: `blog.php`, `posts.php`, `homepage.php`, `single-products.php` for a post type called `product`, `archive-{taxonomy}.php`.

The ones that do work, in the source of the current core: `front-page.php` for the front page, whether it shows posts or a static page; `home.php`, then `index.php`, for the page that lists posts; for pages `page-{slug}.php`, then `page-{id}.php`, then `page.php`; `singular.php` is the fallback for both posts and pages before `index.php`; for a post type `single-{post_type}-{slug}.php`, `single-{post_type}.php`, then `single.php`; `archive-{post_type}.php` only when the type was registered with `has_archive`; for terms `category-{slug}.php`, `category-{id}.php` and `category.php`, with `taxonomy-{taxonomy}-{term}.php` (the term slug) for custom taxonomies. A file with a `Template Name:` comment is a template a user can choose for a page; for a normal page that choice is checked before the file names, but the front page is tested earlier, so `front-page.php` still wins there.

The most common mix-up is `home.php` against `front-page.php`. When a site shows a static page as its front page, `front-page.php` wins over `page.php`, and `home.php` is used for the posts page.

## Wrong

```php
<?php
// File: single-products.php   (post type slug is "product")
// File: blog.php              (meant for the posts index)
// WordPress ignores both and falls back to single.php and index.php.
```

## Right

```php
<?php
// File: single-product.php   (post type "product")
// File: home.php             (posts index, "Your latest posts" or the posts page)
// File: front-page.php       (front page, wins over home.php and page.php)
```

## Test

Add a line such as `echo basename( __FILE__ );` to a template, or use the `template_include` filter to log the path, then open each kind of URL. Rename the file and confirm the output changes.

## Applies to

Classic themes on every version. Block themes use the same hierarchy with `.html` files in `templates/`.
