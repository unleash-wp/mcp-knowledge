---
slug: build-settings-page
title: "How to build a settings page with a menu entry"
type: guide
status: released
wordpress:
  min: "4.7"
source: "https://developer.wordpress.org/plugins/settings/settings-api/"
summary: "Register the option with register_setting() and a sanitize callback, show it with the Settings API, and let options.php save it: it checks the nonce and the capability for you."
fix: "Use add_options_page(), register_setting() with sanitize_callback, settings_fields() and do_settings_sections() inside a form that posts to options.php."
aliases: ["settings page", "options page", "plugin settings", "menu item", "admin menu", "add menu page", "save plugin options", "store plugin options", "settings api", "add_options_page", "register_setting"]
signals:
  - match: '\bupdate_option\s*\([^;]{0,300}\$_(?:POST|REQUEST)\b'
    class: suggestion
    language: php
    stripStrings: true
    unless: '\bregister_setting\s*\('
    unlessIn: file
updated: 2026-12-20
---

## Why

Write your own form handler for settings and you must add the nonce, the capability check and the sanitizing yourself. The Settings API does it: `options.php` runs `check_admin_referer()` and `current_user_can( 'manage_options' )` before it saves, and `register_setting()` ties a sanitize callback to the option. Pages under Settings (`add_options_page()`) also show the "Settings saved." notice. The capability in `add_options_page()` decides who sees the page. Delete the option in `uninstall.php`. Request values can be arrays, so the callback must accept anything: `sanitize_text_field()` returns an empty string for an array.

## Right

```php
<?php
add_action(
	'admin_menu',
	function () {
		add_options_page( __( 'Acme', 'acme' ), __( 'Acme', 'acme' ), 'manage_options', 'acme', 'acme_render_page' );
	}
);

add_action(
	'admin_init',
	function () {
		register_setting(
			'acme',
			'acme_label',
			array(
				'type'              => 'string',
				'sanitize_callback' => 'sanitize_text_field',
				'default'           => '',
			)
		);
		add_settings_section( 'acme_main', '', '__return_false', 'acme' );
		add_settings_field( 'acme_label', __( 'Label', 'acme' ), 'acme_render_field', 'acme', 'acme_main', array( 'label_for' => 'acme_label' ) );
	}
);

function acme_render_field() {
	printf( '<input type="text" id="acme_label" name="acme_label" class="regular-text" value="%s">', esc_attr( get_option( 'acme_label' ) ) );
}

function acme_render_page() {
	echo '<div class="wrap"><h1>' . esc_html( get_admin_page_title() ) . '</h1><form method="post" action="options.php">';
	settings_fields( 'acme' );
	do_settings_sections( 'acme' );
	submit_button();
	echo '</form></div>';
}
```

## Test

Log in as an editor and open `options-general.php?page=acme`: WordPress must refuse. As an administrator, save a value with HTML in it and check that the stored option is plain text. Remove the nonce field in the browser tools and save again: the request must be refused.

## Applies to

Plugin and theme settings with one or more fields under Settings. For a top-level menu with `add_menu_page()` call `settings_errors()` yourself, because only pages under Settings print the notice. Give `add_menu_page()` a plain slug such as `acme`: the 7.2 docblock asks for lowercase letters, digits, dashes and underscores, and `__FILE__` becomes a file path. Plugin Check warns about `__FILE__` as slug, reports an external address as slug of a top-level item as an error (put such links inside your page or in a submenu), and warns when the icon is a literal path to a picture file; use a dashicons class instead. Settings that need a REST route or per-user storage need a different approach.
