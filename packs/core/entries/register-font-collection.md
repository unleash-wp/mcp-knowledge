---
slug: register-font-collection
title: "Offering your own fonts in the Font Library with wp_register_font_collection()"
type: guide
status: released
wordpress:
  min: "6.5"
source: "https://developer.wordpress.org/reference/functions/wp_register_font_collection/"
summary: "wp_register_font_collection() adds a collection to the Font Library; font_families is an array or the path or URL of a JSON file, URL data is fetched with wp_safe_remote_get() and cached for a day, and every value is sanitized."
fix: "Call wp_register_font_collection( 'slug', array( 'name' => ..., 'font_families' => ... ) ) on init, with font files you may legally host, and handle that a bad file gives an error, not fonts."
aliases: ["wp_register_font_collection", "font library collection", "wp_unregister_font_collection", "WP_Font_Collection", "font_families json", "fontFace src", "font collection url", "add fonts to font library", "Google Fonts collection"]
updated: 2026-12-20
---

## Why

The Font Library in the site editor lists collections of installable fonts. Core ships one, and a plugin or theme can add its own with `wp_register_font_collection( $slug, $args )`. `$args` needs a `name` and `font_families`; `description` and `categories` are optional; `categories` is a list of `name` and `slug`, and a family refers to them by slug. `font_families` is either an array or a string with the path or URL of a JSON file in the format of the font collection schema. Each family has `font_family_settings` with `name`, `slug`, a CSS `fontFamily` value and a `fontFace` list whose `src` points at the font file, plus optional `categories`. When a collection reads from a URL, core fetches it with `wp_safe_remote_get()`, checks the data, and keeps it in a site transient for a day; a failed request or invalid data returns a `WP_Error` for that collection and shows no fonts. Local files are read when the collection is used. All values go through sanitizing functions, and a slug registered twice reports `_doing_it_wrong`. Registering at `init` is enough, and `wp_unregister_font_collection()` removes a collection, for example the default one. Host the font files yourself or point to a source whose licence allows it: users who install a font from the library copy the files to their own site, and what you list there becomes a promise about the licence.

## Right

```php
<?php
add_action(
	'init',
	static function () {
		wp_register_font_collection(
			'acme-fonts',
			array(
				'name'          => __( 'Acme fonts', 'acme' ),
				'description'   => __( 'Fonts that fit the Acme brand.', 'acme' ),
				'categories'    => array(
					array(
						'name' => __( 'Sans serif', 'acme' ),
						'slug' => 'sans-serif',
					),
				),
				'font_families' => array(
					array(
						'font_family_settings' => array(
							'name'       => 'Acme Sans',
							'slug'       => 'acme-sans',
							'fontFamily' => 'Acme Sans, sans-serif',
							'fontFace'   => array(
								array(
									'fontFamily' => 'Acme Sans',
									'fontStyle'  => 'normal',
									'fontWeight' => '400',
									'src'        => plugins_url( 'fonts/acme-sans.woff2', __FILE__ ),
								),
							),
						),
						'categories'           => array( 'sans-serif' ),
					),
				),
			)
		);
	}
);
```

## Test

Open the site editor, Styles, Typography, then the Font Library and its Install Fonts tab: "Acme fonts" appears with Acme Sans. Registering the same slug twice shows a `_doing_it_wrong` notice.

## Applies to

Plugins and themes on WordPress 6.5 and later with a block theme. Fonts from a remote JSON file depend on the site being able to reach that address.
