---
slug: php-file-missing-abspath-guard
title: "PHP file with top-level code and no ABSPATH guard"
type: security
status: released
wordpress:
  min: "5.0"
source: "https://developer.wordpress.org/plugins/plugin-basics/best-practices/"
summary: "A plugin file that runs code at its top level must stop when it is requested directly, because it then runs without WordPress loaded."
fix: "Put if ( ! defined( 'ABSPATH' ) ) { exit; } at the top of every file that runs code outside class and function definitions."
aliases: ["direct access", "direct file access", "ABSPATH", "protect plugin file", "exit if accessed directly"]
signals:
  - match: '^(?:add_action|add_filter|register_activation_hook|register_deactivation_hook|require_once|require|include_once|include)\b'
    flags: 'm'
    class: context
    language: php
    condition: "Does the file run code at its top level when requested directly, and is it not a bootstrap meant to run without WordPress?"
    unless: '\b(?:ABSPATH|WPINC|WP_UNINSTALL_PLUGIN)\b'
    unlessIn: file
updated: 2026-12-20
---

## Why

Files in `wp-content/plugins` can be requested by URL. Without WordPress loaded, top-level code runs with missing functions, unset globals and none of WordPress's request handling, which can disclose paths or errors or run work that was meant for logged-in admins. WordPress defines `ABSPATH` while it loads, so a file that checks it exits at once when called directly. The Plugin Handbook says this applies to files that contain code outside class or function definitions, such as the main plugin file.

## Wrong

```php
<?php
function acme_register_type() {
	register_post_type( 'acme_product', array( 'public' => true ) );
}
add_action( 'init', 'acme_register_type' );
```

## Right

```php
<?php
if ( ! defined( 'ABSPATH' ) ) {
	exit;
}

function acme_register_type() {
	register_post_type( 'acme_product', array( 'public' => true ) );
}
add_action( 'init', 'acme_register_type' );
```

## Test

Request each PHP file of the plugin by its URL in the browser. The answer must be an empty page, with no PHP error text and no output.

## Applies to

Every plugin or theme file that calls functions or hooks at its top level. Files that only declare functions, or a class without a WordPress parent, need no guard. A class that extends one, such as `WP_Widget`, does. `uninstall.php` checks `WP_UNINSTALL_PLUGIN` instead.
