---
slug: register-setting-missing-sanitize-callback
title: "Setting registered without a sanitize callback"
type: security
status: released
wordpress:
  min: "4.7"
source: "https://developer.wordpress.org/reference/functions/register_setting/"
summary: "A setting registered without sanitize_callback is saved exactly as submitted, so every custom setting needs a callback that cleans its value."
fix: "Pass 'sanitize_callback' in the args array of register_setting(), matched to the data type."
aliases: ["Settings API", "sanitize settings", "sanitize_callback", "register_setting", "save options", "plugin options", "store options", "settings page"]
signals:
  - match: '(?<!function )\bregister_setting\s*\(\s*[^,;]{1,120},\s*[^,;()]{1,120}(?:\)|,\s*(?:array\s*\(|\[)\s*(?:\)|\]|[''"]\w+[''"]\s*=>))'
    class: context
    language: php
    condition: "Does the option hold data from a form or an import?"
    unless: '[''"]sanitize_callback[''"]\s*=>'
    unlessIn: call
  - match: '\bregister_setting\s*\([^;]{0,600}?[''"]sanitize_callback[''"]\s*=>\s*(?:''''|""|false|null)'
    class: context
    language: php
    condition: "Is no other sanitizer attached to the option through the sanitize_option_ filter?"
updated: 2026-12-20
---

## Why

When the Settings API saves a form, a custom option goes through `sanitize_option_{$option}` filters only if something is attached. `register_setting()` attaches your `sanitize_callback`, and without one the value is stored as submitted. The `type` argument does not change that on the form path: it describes the data for the REST API. Stored values are later printed or used in queries, so cleaning them on the way in is the first line of defense. Output escaping still applies.

## Wrong

```php
<?php
add_action( 'admin_init', function () {
	register_setting( 'acme_options', 'acme_api_url' );
} );
```

## Right

```php
<?php
add_action( 'admin_init', function () {
	register_setting( 'acme_options', 'acme_api_url', array(
		'type'              => 'string',
		'sanitize_callback' => 'esc_url_raw',
		'default'           => '',
	) );
} );
```

## Test

Save the settings page with a value that contains markup or an invalid URL, then read the option. It must hold the cleaned value, not the raw input.

## Applies to

Each `register_setting()` call for an option that users or imports can change. Options with a fixed set of values use a callback that returns only allowed values and a default otherwise.
