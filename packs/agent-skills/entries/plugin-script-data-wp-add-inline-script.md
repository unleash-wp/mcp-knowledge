---
slug: plugin-script-data-wp-add-inline-script
title: "Passing data to a script with wp_localize_script()"
type: guide
status: released
wordpress:
  min: "4.5"
source: "https://developer.wordpress.org/reference/functions/wp_add_inline_script/"
summary: "wp_localize_script() turns top-level values into strings, so numbers and booleans arrive as text; pass typed data with wp_add_inline_script() and wp_json_encode() instead."
fix: "Print the data with wp_add_inline_script() before the script, encoded with wp_json_encode() and JSON_HEX_TAG | JSON_HEX_AMP."
aliases: ["wp_localize_script", "wp_add_inline_script", "wp_json_encode", "JavaScript data", "pass data to script", "JSON_HEX_TAG"]
updated: 2026-12-20
---

## Why

`WP_Scripts::localize()` casts every top-level scalar to a string and decodes HTML entities, so `true` becomes `"1"` and `0` becomes `"0"`, which is truthy in JavaScript. It was built for translated strings, and since WordPress 5.7 it warns when the data is not an array. `wp_add_inline_script()` prints exactly what it is given, so typed data needs `wp_json_encode()`. `JSON_HEX_TAG` and `JSON_HEX_AMP` write `<`, `>` and `&` as Unicode escapes, so a value that holds a script tag or a comment opener cannot disturb the surrounding script element.

## Wrong

```php
<?php
wp_localize_script( 'acme-app', 'acmeConfig', array(
	'enabled' => true,
	'limit'   => 20,
) );
```

## Right

```php
<?php
wp_add_inline_script(
	'acme-app',
	'window.acmeConfig = ' . wp_json_encode(
		array( 'enabled' => true, 'limit' => 20 ),
		JSON_HEX_TAG | JSON_HEX_AMP
	) . ';',
	'before'
);
```

## Test

Log `typeof window.acmeConfig.enabled` and `typeof window.acmeConfig.limit` in the browser: they must be `boolean` and `number`. Put a script tag and a comment opener into a value and confirm that the page source contains only escapes and that the value arrives unchanged.

## Applies to

Data that a registered script reads at load. Translated strings remain a fit for `wp_set_script_translations()` and the i18n functions.
