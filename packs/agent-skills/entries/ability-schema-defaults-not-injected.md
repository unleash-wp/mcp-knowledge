---
slug: ability-schema-defaults-not-injected
title: "Property defaults in an ability input schema are not applied"
type: guide
status: released
wordpress:
  min: "6.9"
source: "https://developer.wordpress.org/reference/classes/wp_ability/"
summary: "A default on a single input property documents the value but is not filled into the input, so the callback has to read optional keys with a fallback."
fix: "Read optional keys with the null coalescing operator and the same default the schema declares."
aliases: ["schema default", "property default", "optional input", "Undefined array key", "input default value", "input_schema default"]
updated: 2026-12-20
---

## Why

Validation checks `type`, `required` and the other constraints but does not add missing properties. Only a `default` at the schema root is used, and only when the whole input is null. A callback that reads `$input['submit']` for a property with `'default' => false` gets a warning for an undefined key, or null where a boolean was documented, and list abilities fall back to the backing code's own page size instead of the declared one. Keep the `default` in the schema, because clients read it, and repeat it in code.

## Wrong

```php
<?php
function acme_submit_evidence( $input ) {
	if ( $input['submit'] ) {
		acme_send_for_review( $input['dispute_id'] );
	}
}
```

## Right

```php
<?php
function acme_submit_evidence( $input ) {
	$submit = (bool) ( $input['submit'] ?? false );
	if ( $submit ) {
		acme_send_for_review( $input['dispute_id'] );
	}
}
```

## Test

Call the ability with only the required keys and with debugging on. No undefined key warning may appear, and the result must match a call that passes the default value explicitly.

## Applies to

Execute and permission callbacks of abilities that declare optional input properties, on WordPress 6.9 and later.
