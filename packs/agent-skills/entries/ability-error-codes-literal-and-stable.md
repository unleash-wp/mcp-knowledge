---
slug: ability-error-codes-literal-and-stable
title: "Ability errors with generic or translated codes"
type: guide
status: released
wordpress:
  min: "6.9"
source: "https://github.com/WordPress/wordpress-develop/blob/6a222c3a55efc98072b6acfed96ddabc0eb531d1/src/wp-includes/abilities-api/class-wp-ability.php"
summary: "Ability callbacks should return a WP_Error with a literal, prefixed code that never changes and a translated message that says what went wrong and what the caller can do next."
fix: "Use a code such as acme_book_not_found as a plain string and put the translatable text in the message only."
aliases: ["WP_Error code", "error code", "ability error", "translated error code", "error message next step", "acme_not_found"]
updated: 2026-12-20
---

## Why

Callers branch on the code, so a code like `error` tells them nothing and a code passed through `__()` changes with the site language. Messages are translated for people, and some clients show only the message, so it has to carry the useful part: what failed and what to try next. Errors from a backing service, such as a payment provider, should keep their own code instead of being wrapped in a new one that hides the cause. Document the codes callers can act on in the ability description.

## Wrong

```php
<?php
function acme_get_book( $input ) {
	$book = acme_find_book( $input['id'] );
	if ( ! $book ) {
		return new WP_Error( 'error', 'Failed.' );
	}
	return $book;
}
```

## Right

```php
<?php
function acme_get_book( $input ) {
	$book = acme_find_book( $input['id'] );
	if ( ! $book ) {
		return new WP_Error(
			'acme_book_not_found',
			__( 'No book has this ID. List the books to find a valid ID.', 'acme' )
		);
	}
	return $book;
}
```

## Test

Call the ability with an unknown ID and read `get_error_code()`. It must be the same string in every site language. Read the message and check that it names the problem and the next step.

## Applies to

Execute and permission callbacks of abilities. Codes use the plugin slug as prefix, lowercase, with underscores.
