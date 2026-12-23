---
slug: child-theme-template-directory-functions
title: "get_template_directory() is the parent theme: use get_stylesheet_directory() or get_theme_file_path()"
type: ai-mistake
status: released
wordpress:
  min: "4.7"
source: "https://developer.wordpress.org/themes/classic-themes/basics/including-css-javascript/"
summary: "get_template_directory() and get_template_directory_uri() always point to the parent theme, so a file that a child theme adds or replaces is never found; get_theme_file_path() and get_theme_file_uri() check the child first."
fix: "For files that a child may override use get_theme_file_path() or get_theme_file_uri(); use get_stylesheet_directory() for the active theme and get_template_directory() only for the parent on purpose."
aliases: ["get_template_directory", "get_stylesheet_directory", "get_theme_file_path", "get_theme_file_uri", "get_template_directory_uri", "parent_theme_file_path", "locate_template", "require inc file theme", "child theme file not found", "is_child_theme"]
updated: 2026-12-20
---

## Why

The names are confusing: "template" is the parent theme and "stylesheet" is the active theme, which is the child if there is one. Without a child both return the same path. With a child, `get_template_directory()` still returns the parent folder, so `require get_template_directory() . '/inc/helpers.php'` never loads a replacement from the child, and an image in the child's `assets` folder is not found with `get_template_directory_uri()`.

`get_theme_file_path( 'inc/helpers.php' )` and `get_theme_file_uri( 'assets/logo.svg' )` look in the child folder first and then in the parent. That is what most theme code needs, and it is also the rule `get_template_part()` and `locate_template()` follow. `get_parent_theme_file_path()` and `get_parent_theme_file_uri()` name the parent on purpose. Do not put a request value into the file name; see the entry on template part names from a request.

## Wrong

```php
<?php
require_once get_template_directory() . '/inc/helpers.php';
$logo = get_template_directory_uri() . '/assets/logo.svg';
```

## Right

```php
<?php
require_once get_theme_file_path( 'inc/helpers.php' );
$logo = get_theme_file_uri( 'assets/logo.svg' );
```

## Test

Activate a child theme that has its own `assets/logo.svg`: the Wrong version prints the parent's image, the Right version the child's. Delete the child's file and check that the parent's file is used.

## Applies to

Themes and plugins on 4.7 and later that load files from the active theme. Child themes of classic and block themes.
