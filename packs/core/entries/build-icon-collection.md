---
slug: build-icon-collection
title: "How to register a custom icon collection and icons"
type: guide
status: released
wordpress:
  min: "7.1"
source: "https://developer.wordpress.org/reference/functions/wp_register_icon_collection/"
summary: "Register a collection with wp_register_icon_collection() and then icons named collection/name with wp_register_icon(), on init and only when the functions exist."
fix: "On init call function_exists(), register the collection first, then each icon with a label and either content or file_path, and print it with wp_get_icon()."
aliases: ["icon collection", "custom icons", "register icon", "wp_register_icon", "wp_register_icon_collection", "icon library", "svg icons", "icon picker", "register a custom icon collection", "own icons"]
updated: 2026-12-20
---

## Why

The icon registry arrived in 7.1, so older sites do not have the functions: test with `function_exists()` and do nothing otherwise. Register on `init`, after core has added its own collections at priority 0. Register the collection first: an icon whose collection is unknown is refused and logs a notice. The slug is lowercase letters, digits, hyphens and underscores. An icon name has the form `collection/icon-name`, in lowercase, and the `core` and `core-admin` collections belong to core. Give each icon a `label` and exactly one of `content` (SVG markup) or `file_path`, never both. Both functions return `false` when they refuse, so check the result. With `file_path`, `wp_register_icon()` checks neither the path nor the `.svg` ending: a wrong path still returns `true`, and only the first read finds out, logs a notice and `wp_get_icon()` gives an empty string. The markup is cleaned on that first read as well. `public` on a collection and `keywords` on an icon need 7.2; leave them out when 7.1 must work. Print an icon with `wp_get_icon()`, which returns an empty string for an unknown name. Remove an icon with `wp_unregister_icon()` or a whole collection, icons included, with `wp_unregister_icon_collection()`, on `init` after the registering code. The editor reads icons from the read-only routes `/wp/v2/icons` and `/wp/v2/icon-collections`, and the Icon block picker has one tab per collection.

## Right

```php
<?php
add_action(
	'init',
	function () {
		if ( ! function_exists( 'wp_register_icon_collection' ) ) {
			return;
		}
		if ( ! wp_register_icon_collection( 'acme', array( 'label' => __( 'Acme', 'acme' ) ) ) ) {
			return;
		}
		wp_register_icon(
			'acme/arrow-left',
			array(
				'label'     => __( 'Arrow left', 'acme' ),
				'file_path' => __DIR__ . '/icons/arrow-left.svg',
			)
		);
	}
);

// Where the icon is shown. A missing file shows up here as an empty string.
$acme_icon = function_exists( 'wp_get_icon' ) ? wp_get_icon( 'acme/arrow-left', array( 'size' => 16 ) ) : '';
```

## Test

On 7.2 call `wp_get_icon( 'acme/arrow-left' )` and check that SVG markup comes back. Register the icon with both `content` and `file_path`: it must return `false` and log a notice. Point `file_path` at a missing file: registering returns `true`, but `wp_get_icon()` returns an empty string and logs a notice. Run the plugin on 7.0 without the registry: no fatal error and no notice.

## Applies to

Plugins and themes that ship their own icons. Icons in a non-public collection (7.2) stay available to server code but are not offered in the editor picker. SVG from `content` is reduced to safe markup when it is registered, SVG from `file_path` on the first read, so keep scripts and external references out of it.
