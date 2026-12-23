---
slug: directory-requires-at-least-matches-used-functions
title: "Requires at least lower than the WordPress version of a function the plugin calls"
type: ai-mistake
status: released
wordpress:
  min: "6.5"
source: "https://developer.wordpress.org/plugins/plugin-basics/header-requirements/"
summary: "A function that is newer than the Requires at least header ends in a fatal error on the old versions the header allows. Raise the header to the version where the function was added, or guard the call."
fix: "Find the @since version of each WordPress function you call; set Requires at least to the highest one, or wrap newer calls in function_exists()."
aliases: ["Requires at least", "wp_function_not_compatible_with_requires_wp", "function since version", "undefined function WordPress older version", "minimum WordPress version", "function_exists guard", "@since tag", "WP_Functions_Compatibility", "Plugin Check requires wp", "call to undefined function"]
updated: 2026-12-20
---

## Why

The header `Requires at least` tells WordPress and the directory the lowest version the plugin works on (see the plugin header handbook). An AI copies a header like `Requires at least: 5.2` from an old template and then uses current functions. On a site with an older WordPress the call fails with "Call to undefined function" and the site shows a critical error. Plugin Check compares the functions in the code with the version in which each was added and reports a function that is newer than the header.

Every function in core documents its first version in the `@since` tag of its docblock. In the 7.2 source `wp_enqueue_script_module()` is `@since 6.5.0` and its `$args` parameter is `@since 6.9.0` (`script-modules.php`). A plugin that calls it with a header of 6.2 breaks on 6.2, 6.3 and 6.4.

Pick one of two ways. Raise `Requires at least` to the highest `@since` of the functions you call, and keep the number honest. Or keep the lower number and guard the newer call with `function_exists()`, with a fallback that works on older versions. A new parameter of an old function is not caught by `function_exists()`; the header has to be raised, or the call needs a version check.

Since WordPress 5.8 the directory reads this value from the main plugin file, not from `readme.txt`; see `directory-plugin-header-fields`.

## Wrong

```php
<?php
/*
 * Plugin Name:       Acme Forms
 * Requires at least: 5.2
 */
add_action(
	'wp_enqueue_scripts',
	static function () {
		wp_enqueue_script_module( 'acme-forms', plugins_url( 'build/form.js', __FILE__ ) );
	}
);
```

## Right

```php
<?php
/*
 * Plugin Name:       Acme Forms
 * Requires at least: 6.5
 */
add_action(
	'wp_enqueue_scripts',
	static function () {
		wp_enqueue_script_module( 'acme-forms', plugins_url( 'build/form.js', __FILE__ ) );
	}
);
```

## Test

Run Plugin Check on the Wrong plugin: it reports that `wp_enqueue_script_module` is newer than the required version. With the Right header, the report is clean. To see the failure itself, activate the Wrong plugin on a test site with WordPress 6.4 and load the page: the call stops with an undefined function error.

## Applies to

Plugins and themes that name a minimum WordPress version. The PHP minimum has the same rule; see `php-requires-header-and-newer-language-features`.
