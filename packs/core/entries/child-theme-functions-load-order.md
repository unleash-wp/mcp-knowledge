---
slug: child-theme-functions-load-order
title: "Child theme functions.php runs before the parent: hook priorities and function_exists()"
type: guide
status: released
wordpress:
  min: "3.0"
source: "https://developer.wordpress.org/themes/advanced-topics/child-themes/"
summary: "WordPress includes the child's functions.php first and the parent's second, and both run; a child that redefines a parent function gets a fatal error unless the parent wrapped it in function_exists(), and a child hook at the same priority runs before the parent's."
fix: "Do not copy the parent's functions.php; add new hooks, use a later priority to override, and call remove_action() on after_setup_theme or later with the parent's priority."
aliases: ["child theme functions.php", "cannot redeclare function child theme", "function_exists parent theme", "remove_action parent theme", "after_setup_theme priority child", "child theme override function", "get_template_directory vs get_stylesheet_directory", "parent theme hook"]
updated: 2026-12-20
---

## Why

`wp-settings.php` loops over the active themes and includes `functions.php` of each: the child comes first and the parent second. Unlike templates, the child's file does not replace the parent's. Both load, in that order. Three results follow.

First, defining a function with the name of a parent function stops the site with a "cannot redeclare" error when the parent has no `function_exists()` guard. Only parents that wrap their functions can have them replaced this way, and it is the child's definition that wins because it is already defined. Second, a hook added by the child at the same priority as the parent's runs earlier, since hooks of the same priority run in the order they were added. To override a parent's setup on `after_setup_theme`, use a later priority such as 11. Third, the parent's hooks do not exist yet when the child's file loads, so `remove_action()` for a parent callback must wait for a later hook, for example `after_setup_theme` at a priority above the parent's, and must use the same priority and callback.

Do not copy the whole parent file into the child: all of its code would run twice or fail. Keep the child file small and let it hold only the changes.

## Right

```php
<?php
// Child theme functions.php
add_action(
	'after_setup_theme',
	function () {
		// The parent registered this on priority 10 as a named function.
		remove_action( 'wp_enqueue_scripts', 'acme_parent_scripts' );
		add_theme_support( 'post-thumbnails' );
	},
	11
);
```

## Test

Activate the child with a parent that adds a script in `acme_parent_scripts()` and check that the script is gone. Add a hook at priority 10 that prints the name of the current theme folder to a log and confirm the child's runs before the parent's.

## Applies to

Child themes of classic and block themes on every version. For files, templates and parts, a child file replaces the parent's file of the same name.
