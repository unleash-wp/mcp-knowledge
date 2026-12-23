---
slug: ability-name-format
title: "Ability name with underscores, capitals or a missing namespace"
type: ai-mistake
status: released
wordpress:
  min: "6.9"
source: "https://developer.wordpress.org/reference/functions/wp_register_ability/"
summary: "An ability name is namespace/name with lowercase letters, digits and dashes only; underscores, capitals or extra slashes make the registration fail."
fix: "Use a name such as acme-books/get-book: one slash, lowercase, dashes instead of underscores."
aliases: ["ability name", "ability id", "Ability Name Format", "namespace/ability", "wp_register_ability name", "underscore in ability name"]
signals:
  - match: '\bwp_register_ability\s*\(\s*[''"][^''"$]*[A-Z_][^''"]*[''"]'
    class: certain
    language: php
updated: 2026-12-20
---

## Why

Generated code often names abilities like PHP functions or REST routes. `WP_Abilities_Registry::register()` accepts only the pattern `^[a-z0-9-]+/[a-z0-9-]+$`. Any other name, such as `acme_books/get_book` or `Acme/GetBook`, calls `_doing_it_wrong()` and returns null, and nothing else reports the failure. The name is also the identifier clients store, so it is part of the public contract once released.

## Wrong

```php
<?php
add_action( 'wp_abilities_api_init', function () {
	wp_register_ability( 'acme_books/get_book', array(
		'label'               => __( 'Get book', 'acme' ),
		'description'         => __( 'Returns one book.', 'acme' ),
		'category'            => 'acme',
		'execute_callback'    => 'acme_get_book',
		'permission_callback' => 'acme_can_read_books',
	) );
} );
```

## Right

```php
<?php
add_action( 'wp_abilities_api_init', function () {
	wp_register_ability( 'acme-books/get-book', array(
		'label'               => __( 'Get book', 'acme' ),
		'description'         => __( 'Returns one book.', 'acme' ),
		'category'            => 'acme',
		'execute_callback'    => 'acme_get_book',
		'permission_callback' => 'acme_can_read_books',
	) );
} );
```

## Test

Load a page with debugging on and expect no notice that the name must contain a namespace prefix. Check that `wp_has_ability( 'acme-books/get-book' )` returns true.

## Applies to

All calls of `wp_register_ability()` on WordPress 6.9 and later. Treat a released name as stable, because clients keep references to it. The examples use the category acme, which must be registered first, see ability-register-on-api-hooks.
