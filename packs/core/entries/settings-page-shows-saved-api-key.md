---
slug: settings-page-shows-saved-api-key
title: "Settings field that prints the saved API key back into the HTML or the REST response"
type: security
status: released
topic: secrets
wordpress: {}
source: "https://developer.wordpress.org/reference/functions/register_setting/"
summary: "A settings field with value=get_option( key ), or a setting with show_in_rest, sends the stored secret to every page view and to any script on the screen, so one XSS bug or one shoulder surf reads it."
fix: "Print an empty password field with a short hint, keep the old value when the field is sent empty, save a new value only when one is typed, and leave show_in_rest off for secrets."
aliases: ["API key shown in settings", "password field value get_option", "type password value", "show_in_rest secret", "wp/v2/settings api key", "mask api key", "settings secret placeholder", "key in page source", "CWE-200", "CWE-522"]
updated: 2026-12-20
---

## Why

A field that prints the saved key puts it into the page source on every visit and to any injected script. `type="password"` only hides the dots. `register_setting()` with `show_in_rest` adds the option to `/wp/v2/settings`, which answers users with `manage_options` and hands the secret to JavaScript.

An admin only needs to know that a key is saved and to replace it. So the field is empty with a hint, and the sanitize callback keeps the old value when the field comes back empty, otherwise a form sent empty erases the key. Offer a separate button to remove it; see `hardcoded-api-keys-secrets` for constants.

## Wrong

```php
<?php
register_setting( 'acme', 'acme_api_key', array( 'show_in_rest' => true ) );

function acme_api_key_field() {
	printf( '<input type="text" name="acme_api_key" value="%s" class="regular-text" />', esc_attr( get_option( 'acme_api_key' ) ) );
}
```

## Right

```php
<?php
register_setting(
	'acme',
	'acme_api_key',
	array(
		'type'              => 'string',
		'sanitize_callback' => 'acme_sanitize_api_key',
		'show_in_rest'      => false,
	)
);

function acme_sanitize_api_key( $value ) {
	$value = is_string( $value ) ? sanitize_text_field( $value ) : '';
	return '' === $value ? (string) get_option( 'acme_api_key', '' ) : $value;
}

function acme_api_key_field() {
	$saved = (string) get_option( 'acme_api_key', '' );
	$hint  = '' === $saved ? '' : __( 'A key is saved. Type a new one to replace it.', 'acme' );
	printf( '<input type="password" name="acme_api_key" value="" autocomplete="new-password" class="regular-text" placeholder="%s" />', esc_attr( $hint ) );
}
```

## Test

Save a key, reload the screen and view the page source: the key is nowhere in it, and the field is empty. Submit the form with the field empty: the key stays. Type a new key: it is replaced. Call `/wp/v2/settings` as an admin: the option is not listed. Use a fake key such as `test-key-123`.

## Applies to

Settings pages, Customizer controls, block editor sidebars and any REST setting that holds an API key, token, webhook secret or password. Do not echo the last characters of a key either; a hint that a key exists is enough. The remove button calls `delete_option()`, because `update_option()` with an empty string goes through the same `sanitize_callback` and keeps the old key. Keep the key out of error messages, the debug log and the output of a connection test. `wp-admin/options.php` shows every option in a text field (only serialized arrays and objects and core's connector keys are hidden), so a constant is safer where the host allows it.
