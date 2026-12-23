---
slug: classic-theme-customizer-sanitize-callback
title: "Customizer setting without sanitize_callback, or printed without escaping"
type: ai-mistake
status: released
wordpress:
  min: "3.4"
source: "https://developer.wordpress.org/themes/classic-themes/customize-api/"
summary: "A setting added with $wp_customize->add_setting() that has no sanitize_callback stores whatever the browser sends, and get_theme_mod() output is then printed raw in the template."
fix: "Give every setting a sanitize_callback that fits its type, register it on customize_register, and escape the stored value again where it is printed."
aliases: ["customize_register", "add_setting", "sanitize_callback", "get_theme_mod", "theme_mod xss", "add_control", "sanitize_hex_color", "esc_url_raw", "wp_customize", "capability edit_theme_options"]
updated: 2026-12-20
---

## Why

Everything a user types into the Customizer arrives as a request value for a setting. `WP_Customize_Setting` attaches your `sanitize_callback` to the filter `customize_sanitize_{id}` and runs it on every value before saving. With no callback the value passes through unchanged. A person who can use the Customizer has `edit_theme_options`, but that person does not always have `unfiltered_html` (a site administrator on a multisite network does not), and a stored script tag then runs for every visitor.

Choose the callback by type: `sanitize_hex_color` for colors, `esc_url_raw` for URLs, `absint` for numbers, `sanitize_text_field` for plain text, `wp_kses_post` for text with markup, and a function of your own that checks against a list for choices. Sanitizing on input is not the end: escape again in the template with `esc_html()`, `esc_url()` or `esc_attr()`, because the option can also be changed by import, by WP-CLI or by a plugin. The `default` value in `add_setting()` is used when the mod is not set.

## Wrong

```php
<?php
add_action(
	'customize_register',
	function ( $wp_customize ) {
		$wp_customize->add_setting( 'acme_tagline' );
		$wp_customize->add_control( 'acme_tagline', array( 'section' => 'title_tagline', 'type' => 'text' ) );
	}
);
// header.php
echo get_theme_mod( 'acme_tagline' );
```

## Right

```php
<?php
add_action(
	'customize_register',
	function ( $wp_customize ) {
		$wp_customize->add_setting(
			'acme_tagline',
			array(
				'default'           => '',
				'sanitize_callback' => 'sanitize_text_field',
			)
		);
		$wp_customize->add_control( 'acme_tagline', array( 'label' => __( 'Header line', 'acme' ), 'section' => 'title_tagline', 'type' => 'text' ) );
	}
);
// header.php
echo esc_html( get_theme_mod( 'acme_tagline', '' ) );
```

## Test

In the Customizer enter `<script>alert(1)</script>` in the field and publish: with the Wrong version the front end runs the script, with the Right version it shows no tag. Check the stored value with `wp theme mod get acme_tagline`.

## Applies to

Classic themes and plugins that use the Customize API. Block themes can still use the Customizer for custom settings.
