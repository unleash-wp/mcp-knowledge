---
slug: enqueue-version-footer-and-strategy
title: "Script or style enqueued without a version, and scripts left in the head"
type: ai-mistake
status: released
wordpress:
  min: "6.3"
source: "https://developer.wordpress.org/reference/functions/wp_enqueue_script/"
summary: "Without a version argument WordPress adds its own version number to the URL, so browsers keep an old file after a plugin update. Pass the plugin version, and load scripts in the footer with a defer strategy."
fix: "Pass your plugin version as the fourth argument, and as the fifth use array( 'in_footer' => true, 'strategy' => 'defer' ) for scripts that do not need to run early."
aliases: ["enqueue version", "cache busting", "in_footer", "script strategy defer", "async script", "EnqueuedResourceParameters", "script in head blocks rendering", "style version argument", "Plugin Check enqueued scripts", "scripts in footer"]
updated: 2026-12-20
---

## Why

An AI often writes `wp_enqueue_script( 'acme', $url )` and stops there. The docblock of `wp_enqueue_script()` in the 7.2 source says what the missing arguments mean:

- `$ver`: a string that is added to the address as a query string for cache busting. With the default `false`, WordPress adds its own version number, so the address does not change when the plugin changes, and visitors keep the old file after an update. `null` adds no version at all. Pass the plugin version, for example a constant that is set from the plugin header.
- `$args` (since 6.3): an array in place of the old boolean. `in_footer` defaults to false, so the script is printed in the head and blocks the page while it loads. `strategy` can be `defer` or `async`; WordPress picks the best strategy that fits the script and its dependencies.

`wp_enqueue_style()` takes a version as its fourth argument in the same way. Plugin Check and the coding standards report a missing version, and its performance checks report scripts in the head and scripts without a loading strategy. A script that has to run before the page is drawn can stay in the head; give the reason in a comment.

Enqueue only on the pages that need the file; see `enqueue-scripts-styles-global-scope`. Do not write the `<script>` tag by hand; see `classic-theme-enqueue-styles-scripts`.

## Wrong

```php
<?php
add_action(
	'wp_enqueue_scripts',
	static function () {
		wp_enqueue_style( 'acme-forms', plugins_url( 'css/form.css', __FILE__ ) );
		wp_enqueue_script( 'acme-forms', plugins_url( 'js/form.js', __FILE__ ), array( 'jquery' ) );
	}
);
```

## Right

```php
<?php
add_action(
	'wp_enqueue_scripts',
	static function () {
		wp_enqueue_style( 'acme-forms', plugins_url( 'css/form.css', __FILE__ ), array(), ACME_FORMS_VERSION );
		wp_enqueue_script(
			'acme-forms',
			plugins_url( 'js/form.js', __FILE__ ),
			array( 'jquery' ),
			ACME_FORMS_VERSION,
			array(
				'in_footer' => true,
				'strategy'  => 'defer',
			)
		);
	}
);
```

## Test

Open the page source: in the Wrong version the script and style links end in `?ver=` followed by the WordPress version, and the script sits in the head. In the Right version they end in the plugin version, and the script is printed before the closing body tag with `defer`. Change the plugin version and check that the address changes.

## Applies to

Plugins and themes on WordPress 6.3 or later for the `$args` array. Before 6.3 the fifth argument is the boolean for the footer.
