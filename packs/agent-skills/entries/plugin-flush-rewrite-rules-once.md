---
slug: plugin-flush-rewrite-rules-once
title: "flush_rewrite_rules() called on every request"
type: guide
status: released
wordpress:
  min: "4.5"
source: "https://developer.wordpress.org/reference/functions/flush_rewrite_rules/"
summary: "Flushing rewrite rules rebuilds and stores them and may rewrite .htaccess, so do it only on activation and deactivation, after the post types and rules are registered."
fix: "Call flush_rewrite_rules() from the activation callback after registering the post types, and from deactivation after unregistering them."
aliases: ["flush_rewrite_rules", "rewrite rules", "refresh permalinks", "404 custom post type", "register_post_type activation"]
updated: 2026-12-20
---

## Why

`flush_rewrite_rules()` deletes and regenerates the rewrite rules, saves them to the database and, in its default hard mode, tries to write the server rules file. Running it on `init` repeats that work on every request, adds database writes and can fail on read-only file systems. Flushing before the post types and rules exist also stores a rule set without them, so their URLs answer 404 until someone visits the permalink settings.

## Wrong

```php
<?php
add_action( 'init', function () {
	register_post_type( 'acme_book', array( 'public' => true, 'show_in_rest' => true ) );
	flush_rewrite_rules();
} );
```

## Right

```php
<?php
function acme_register_types() {
	register_post_type( 'acme_book', array( 'public' => true, 'show_in_rest' => true ) );
}
add_action( 'init', 'acme_register_types' );

register_activation_hook( __FILE__, function () {
	acme_register_types();
	flush_rewrite_rules();
} );
register_deactivation_hook( __FILE__, function () {
	unregister_post_type( 'acme_book' );
	flush_rewrite_rules();
} );
```

## Test

Activate the plugin on a clean site and open a single book URL: it must load without visiting the permalink settings. Check with a query logger that normal page loads do not write the `rewrite_rules` option.

## Applies to

Plugins that add post types, taxonomies or rewrite rules. The deactivation callback unregisters the post type first, because the plugin is still loaded and its rules would otherwise survive the flush. A soft flush with `false` skips the server rules file and fits when only the database rules change.
