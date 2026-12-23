---
slug: admin-scripts-not-concatenated
title: "Admin scripts and styles are no longer concatenated: load-scripts.php and load-styles.php"
type: change
status: released
wordpress:
  min: "7.2"
source: "https://developer.wordpress.org/reference/classes/wp_scripts/"
summary: "In 7.2 core stops combining admin scripts and styles; wp-admin/load-scripts.php and load-styles.php answer 410 Gone, the concat properties of WP_Scripts and WP_Styles are deprecated, and the compress constants are gone from Site Health."
fix: "Enqueue with wp_enqueue_script() and wp_enqueue_style() as usual, and remove code that links to load-scripts.php or load-styles.php or reads the concat properties."
aliases: ["load-scripts.php", "CONCATENATE_SCRIPTS", "COMPRESS_SCRIPTS", "COMPRESS_CSS", "do_concat", "WP_Scripts concat", "script concatenation removed", "in_default_dir", "410 Gone scripts", "load-styles.php", "WP_Styles concat"]
updated: 2026-12-20
---

## Why

Older WordPress joined the core scripts and styles of an admin screen into one file served by `wp-admin/load-scripts.php?load=...` or `load-styles.php`, switched by constants such as `CONCATENATE_SCRIPTS` and `COMPRESS_SCRIPTS`. In 7.2 this is gone. Both files are marked deprecated and only send `410 Gone` with a short text before WordPress loads, so old links and bot requests are cheap. In `WP_Scripts` the properties `$concat`, `$do_concat`, `$print_html`, `$print_code`, `$ext_handles`, `$ext_version` and `$default_dirs` and the method `in_default_dir()` are deprecated since 7.2.0, and `in_default_dir()` calls `_deprecated_function()`; `WP_Styles` carries the same markers. The Site Health debug data no longer lists `COMPRESS_SCRIPTS` and `COMPRESS_CSS`. Code that depended on the old behavior breaks quietly: a plugin that printed its own `<script src=".../load-scripts.php?load=...">`, a caching rule that whitelisted that URL, a test that waited for one combined request, or a filter that read `$wp_scripts->concat` to find out what loaded. Scripts and styles now load as separate files, so use `wp_enqueue_script()` with dependencies and, for loading cost, the `strategy` argument (`defer`, `async`) and script modules instead of building a bundle path by hand.

## Wrong

```php
<?php
add_action(
	'admin_head',
	static function () {
		echo '<script src="' . esc_url( admin_url( 'load-scripts.php?load=jquery-core,jquery-migrate' ) ) . '"></script>';
	}
);
```

## Right

```php
<?php
add_action(
	'admin_enqueue_scripts',
	static function () {
		wp_enqueue_script( 'acme-admin', plugins_url( 'admin.js', __FILE__ ), array( 'jquery' ), '1.0.0', array( 'strategy' => 'defer' ) );
	}
);
```

## Test

On 7.2 request `/wp-admin/load-scripts.php?load=jquery-core` and `/wp-admin/load-styles.php?load=dashicons`: the status is 410. Open an admin screen with the right version and check that `admin.js` and jQuery load as separate requests and that `admin.js` runs.

## Applies to

Plugins, themes and server rules on WordPress 7.2 and later. The same holds for `load-styles.php`; styles are enqueued as single files.
