---
slug: classic-theme-add-theme-support-timing
title: "add_theme_support() called too late or the title tag written by hand"
type: ai-mistake
status: released
wordpress:
  min: "4.1"
source: "https://developer.wordpress.org/reference/functions/add_theme_support/"
summary: "add_theme_support() belongs in functions.php or on after_setup_theme; title-tag must be registered before wp_loaded, and a hand-written title element next to it prints a second title."
fix: "Register title-tag, post-thumbnails, html5 and similar features in a function on after_setup_theme and delete the hard-coded title element from header.php."
aliases: ["after_setup_theme", "add_theme_support", "title-tag", "post-thumbnails", "html5 theme support", "editor-styles", "custom-logo", "wp_loaded", "_wp_render_title_tag", "set_post_thumbnail_size"]
updated: 2026-12-20
---

## Why

Theme support flags are read early. The core comment says the call must be in `functions.php` or on `after_setup_theme`, and `init` may be too late for some features. For `title-tag` core reports a `_doing_it_wrong()` notice and ignores the call once `wp_loaded` has fired, so it cannot sit in `header.php`. Admin screens read the flags too, so register them on `after_setup_theme` and not later.

With `title-tag` core prints the title by itself on `wp_head` at priority 1 and builds it from the site name, the page and the request. The theme must then not print its own `title` element, otherwise the page has two. A custom `wp_title()` call is the old way and is not needed any more.

The `html5` feature needs a list of the markup it applies to, such as `search-form`, `comment-form`, `comment-list`, `gallery` and `caption`. The values `style` and `script` are deprecated and unused since 7.0. Theme setup runs on every request, so it belongs in one function. Image sizes made with `add_image_size()` go in the same function.

## Wrong

```php
<?php
// header.php
add_theme_support( 'title-tag' );
?>
<head>
	<title><?php wp_title( '|', true, 'right' ); ?></title>
	<?php wp_head(); ?>
</head>
```

## Right

```php
<?php
add_action(
	'after_setup_theme',
	function () {
		add_theme_support( 'title-tag' );
		add_theme_support( 'post-thumbnails' );
		add_theme_support( 'html5', array( 'search-form', 'comment-form', 'comment-list', 'gallery', 'caption' ) );
		add_theme_support( 'editor-styles' );
		add_editor_style( 'assets/editor.css' );
	}
);
```

## Test

Open a page and count `title` elements in the source: exactly one. Turn on `WP_DEBUG` and load the front end with the Wrong version: a notice names `title-tag` and `wp_loaded`.

## Applies to

Classic themes and hybrid themes. The check for `title-tag` is in `add_theme_support()` since 4.1.
