---
slug: block-script-translations-need-wp-i18n
title: "Editor script with translated strings and no script translations"
type: ai-mistake
status: released
wordpress:
  min: "5.0"
source: "https://developer.wordpress.org/block-editor/how-to-guides/internationalization/"
summary: "Strings that a script translates with __() from @wordpress/i18n stay in English unless the script handle is tied to the text domain with wp_set_script_translations()."
fix: "Call wp_set_script_translations() for the handle, and ship the JSON translation files that wp i18n make-json creates."
aliases: ["wp_set_script_translations", "JS translation", "editor strings not translated", "make-json", "@wordpress/i18n", "block translation", "load_plugin_textdomain JavaScript"]
signals:
  - match: '\bwp_(?:register|enqueue)_script\s*\([^;]{0,300}[''"]wp-i18n[''"]'
    class: context
    language: php
    condition: "the script translates strings with __() from @wordpress/i18n"
    unless: '\bwp_set_script_translations\s*\('
    unlessIn: file
updated: 2026-12-20
---

## Why

PHP and JavaScript load translations separately. `load_plugin_textdomain()` serves the PHP strings from `.mo` files. The strings in a script come from JSON files, and WordPress only reads them for a handle that has been tied to a text domain with `wp_set_script_translations()`. Without the call the interface stays in English, with no error. For a script that `block.json` registers, WordPress makes the call itself when `block.json` has a `textdomain` and the dependencies of the script contain `wp-i18n`. Scripts that you register or enqueue in PHP need the call.

## Wrong

```php
<?php
if ( ! defined( 'ABSPATH' ) ) {
	exit;
}

add_action( 'init', function () {
	wp_register_script(
		'acme-editor',
		plugins_url( 'build/editor.js', __FILE__ ),
		array( 'wp-blocks', 'wp-i18n' ),
		'1.0.0',
		true
	);
} );
add_action( 'enqueue_block_editor_assets', function () {
	wp_enqueue_script( 'acme-editor' );
} );
```

## Right

```php
<?php
if ( ! defined( 'ABSPATH' ) ) {
	exit;
}

add_action( 'init', function () {
	wp_register_script(
		'acme-editor',
		plugins_url( 'build/editor.js', __FILE__ ),
		array( 'wp-blocks', 'wp-i18n' ),
		'1.0.0',
		true
	);
	wp_set_script_translations( 'acme-editor', 'acme', plugin_dir_path( __FILE__ ) . 'languages' );
} );
add_action( 'enqueue_block_editor_assets', function () {
	wp_enqueue_script( 'acme-editor' );
} );
```

## Test

Switch the user or site language to one that has a translation, open the editor and check the strings of the script. Check that the `languages` folder holds a file named `acme-{locale}-{handle}.json` or `acme-{locale}-{md5}.json`; `wp i18n make-json` writes the second form. The text domain in the script must match the one in the call.

## Applies to

Editor and view scripts of blocks and plugins. For blocks that only use `block.json`, check that the generated asset file lists `wp-i18n`; otherwise WordPress skips the call.
