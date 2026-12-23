---
slug: theme-security-file-edit-and-custom-css
title: "File editor constants and custom CSS that a theme prints from an option"
type: ai-mistake
status: released
wordpress: {}
source: "https://developer.wordpress.org/advanced-administration/wordpress/wp-config/"
summary: "DISALLOW_FILE_EDIT belongs in wp-config.php, not in a theme, or it ends with the theme. CSS that an admin types and a theme prints from a raw option needs the edit_css capability and tag stripping, as core's Additional CSS has."
fix: "Define DISALLOW_FILE_EDIT in wp-config.php. For CSS, use theme.json or core Additional CSS; if you store CSS yourself, save only for edit_css, strip tags and print it with wp_add_inline_style()."
aliases: ["DISALLOW_FILE_EDIT", "DISALLOW_FILE_MODS", "theme editor disabled", "custom css option", "additional css", "edit_css", "style tag from option", "theme custom css field", "file editor plugin editor", "wp-config hardening"]
updated: 2026-12-20
---

## Why

`DISALLOW_FILE_EDIT` removes the theme and plugin file editors: the capabilities `edit_themes`, `edit_plugins` and `edit_files` are refused for everybody. A theme can define it in `functions.php`, but then the protection lasts only while that theme is active, and it is set after other code has loaded. The constant belongs in `wp-config.php` above the line that loads `wp-settings.php`. `DISALLOW_FILE_MODS` goes further and also blocks installing and updating. CSS is the second half of the mistake. Core maps the capability `edit_css` to `unfiltered_html`, so on multisite only super admins and on a single site people who hold `unfiltered_html` (administrators and editors) have the capability, and the Customizer screen also needs `edit_theme_options`, so in practice administrators change it. Core checks a saved value for a closing `</style` tag and refuses it. A theme option that is saved by a form with a weaker check, and echoed into a `style` element as it is, lets a user close the element and write script.

## Wrong

```php
<?php
// functions.php
define( 'DISALLOW_FILE_EDIT', true );

add_action( 'wp_head', function () {
	echo '<style>' . get_option( 'acme_custom_css' ) . '</style>';
} );
```

## Right

```php
<?php
// wp-config.php, above the line that requires wp-settings.php
define( 'DISALLOW_FILE_EDIT', true );

// functions.php
add_action( 'wp_enqueue_scripts', function () {
	$css = wp_strip_all_tags( (string) get_option( 'acme_custom_css', '' ) );
	if ( '' !== $css ) {
		wp_register_style( 'acme-custom', false );
		wp_enqueue_style( 'acme-custom' );
		wp_add_inline_style( 'acme-custom', $css );
	}
} );
// The form that saves the option checks current_user_can( 'edit_css' ) and a nonce.
```

## Test

Switch to another theme: with the constant in `functions.php` the editor comes back, with the constant in `wp-config.php` it stays gone. Save `</style><b>x</b>` as the option: the first version prints the tag, the second prints nothing harmful.

## Applies to

`wp-config.php` for the constants. Themes and plugins that store CSS. Block themes: put fixed CSS in `theme.json` under `styles.css` or in a style file instead of an option.
