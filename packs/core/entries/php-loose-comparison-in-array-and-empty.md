---
slug: php-loose-comparison-in-array-and-empty
title: "Loose comparison, in_array without strict and empty() give surprising results"
type: ai-mistake
status: released
wordpress: {}
source: "https://www.php.net/manual/en/language.operators.comparison.php"
summary: "A loose check (==, in_array without a third argument, switch) converts types, so '1e3' equals '1000' and empty( '0' ) is true; this breaks allow-lists and 'is it set' tests."
fix: "Compare with === and !==, pass true as the third argument of in_array() and array_search(), and test strings with isset() or === '' instead of empty()."
aliases: ["in_array strict", "in_array true third parameter", "loose comparison php", "empty zero string", "empty zero", "type juggling", "== vs ===", "array_search strict"]
updated: 2026-12-20
---

## Why

With `==`, PHP converts values before it compares them. Two numeric strings compare as numbers, so `"1e3" == "1000"` is true. `in_array( $value, $list )` uses the same loose rule, and so does `switch`. PHP 8 made `0 == "abc"` false, but numeric strings, `null == false` and `"1" == "01"` still match, so an allow-list of IDs, hashes or slugs can accept the wrong input. `empty()` treats the string `"0"` as empty, so a field with the value 0, or a quantity of "0", looks missing. Security checks such as comparing tokens belong to `hash_equals()`.

## Wrong

```php
<?php
$allowed = array( '1000', '2000' );
if ( in_array( $_GET['id'], $allowed ) ) { // "1e3" passes.
	do_something();
}
if ( empty( $_POST['qty'] ) ) { // "0" counts as missing.
	$qty = 1;
}
```

## Right

```php
<?php
check_admin_referer( 'acme_save' );
$allowed = array( '1000', '2000' );
$id      = isset( $_GET['id'] ) ? sanitize_text_field( wp_unslash( $_GET['id'] ) ) : '';
if ( in_array( $id, $allowed, true ) ) {
	do_something();
}
$qty = isset( $_POST['qty'] ) ? absint( $_POST['qty'] ) : 1;
```

## Test

Send `id=1e3` and `qty=0`. The wrong code accepts the id and replaces the quantity; the right one rejects the id and keeps 0. In PHP, `var_dump( in_array( '1e3', array( '1000' ) ), empty( '0' ) );` prints true twice.

## Applies to

All PHP in plugins and themes; most important for allow-lists, permission checks and request values.
