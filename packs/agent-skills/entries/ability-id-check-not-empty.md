---
slug: ability-id-check-not-empty
title: "ID check with empty() rejects the value 0"
type: guide
status: released
wordpress:
  min: "6.9"
source: "https://www.php.net/manual/en/function.empty.php"
summary: "empty() treats 0, '0' and '' alike, so an ID check built on it rejects valid IDs; test with isset() and an explicit empty-string comparison."
fix: "Check isset() and '' !== $value instead of empty(); let the schema type decide string or integer."
aliases: ["empty()", "ID validation", "required field check", "empty string", "isset", "zero ID"]
signals:
  - match: '\bempty\s*\(\s*\$input\s*\[\s*[''"][a-z_]*id[''"]\s*\]\s*\)'
    class: context
    language: php
    condition: "the value 0 or the string 0 is a legal ID for this field"
updated: 2026-12-20
---

## Why

PHP's `empty()` is true for `0`, `'0'`, `''`, `null`, `false` and an empty array. An execute callback that guards a required ID with it answers "missing" for an ID that was sent, and the caller retries with the same input and gets the same answer. Schema validation already enforces presence and type through `required` and `type`, so the manual check only has to catch what the schema cannot, such as an empty string. The type comes from the schema, so the check must not assume a string.

## Wrong

```php
<?php
function acme_get_order( $input ) {
	if ( empty( $input['order_id'] ) ) {
		return new WP_Error( 'acme_missing_order_id', __( 'An order ID is required.', 'acme' ) );
	}
	return acme_find_order( $input['order_id'] );
}
```

## Right

```php
<?php
function acme_get_order( $input ) {
	if ( ! isset( $input['order_id'] ) || '' === $input['order_id'] ) {
		return new WP_Error( 'acme_missing_order_id', __( 'An order ID is required.', 'acme' ) );
	}
	return acme_find_order( $input['order_id'] );
}
```

## Test

Call the callback with `array( 'order_id' => '0' )` and expect a lookup, not the missing-ID error. Call it with an empty string and with no key and expect the error.

## Applies to

Callbacks that validate IDs, slugs or counters where zero is a real value. Fields where zero is never valid can state that in the schema with `minimum`.
