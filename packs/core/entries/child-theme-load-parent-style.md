---
slug: child-theme-load-parent-style
title: "Child theme: load the parent stylesheet with wp_enqueue_style, not @import"
type: ai-mistake
status: released
wordpress:
  min: "3.4"
source: "https://developer.wordpress.org/themes/advanced-topics/child-themes/"
summary: "A child theme's style.css is loaded by core only if the theme prints get_stylesheet_uri(); the parent's CSS must be enqueued by the child with get_template_directory_uri(), and an @import in style.css blocks rendering."
fix: "Enqueue the parent style with get_template_directory_uri() and the child style with get_stylesheet_uri() on wp_enqueue_scripts, the child depending on the parent."
aliases: ["child theme style.css", "@import parent theme", "get_template_directory_uri", "get_stylesheet_uri", "Template header", "child theme styles missing", "wp_enqueue_style parent-style", "child theme css not loading"]
updated: 2026-12-20
---

## Why

A child theme is a folder with a `style.css` whose header has `Template:` set to the parent folder name. WordPress does not load the parent's CSS on its own: classic themes print their stylesheet through code, usually `get_stylesheet_uri()`, and that function returns the active theme, which is the child. Once the child is active, the parent's `style.css` is not on the page unless the child enqueues it.

The old method, still copied from old guides, was `@import url( '../parent/style.css' );` at the top of the child's CSS. The browser finds the second file only after it has read the first, which delays rendering, and the import ignores the cache version. Enqueue both files. Pointing the parent handle at `get_stylesheet_directory_uri()` is the same mistake in a new form, because that is the child's folder. `get_template_directory_uri()` always points to the parent theme, `get_stylesheet_directory_uri()` and `get_stylesheet_uri()` to the child. A parent that already enqueues its own style under a known handle only needs the child style enqueued with that handle as a dependency. If the parent already prints `get_stylesheet_uri()` itself, that file is the child's `style.css`, and the Right example would load it twice: check the parent's `functions.php` first and enqueue only the parent's own file in that case.

## Wrong

```php
<?php
// Child functions.php: this loads the child's own style.css under the name "parent".
add_action(
	'wp_enqueue_scripts',
	function () {
		wp_enqueue_style( 'parent-style', get_stylesheet_directory_uri() . '/style.css' );
	}
);
```

## Right

```php
<?php
add_action(
	'wp_enqueue_scripts',
	function () {
		wp_enqueue_style( 'acme-parent', get_template_directory_uri() . '/style.css', array(), wp_get_theme( get_template() )->get( 'Version' ) );
		wp_enqueue_style( 'acme-child', get_stylesheet_uri(), array( 'acme-parent' ), wp_get_theme()->get( 'Version' ) );
	}
);
```

## Test

Activate the child and open the front end: both stylesheets appear in the source with the parent first, and the parent's design is intact. Check that the child's rules override those of the parent.

## Applies to

Child themes of classic themes.
