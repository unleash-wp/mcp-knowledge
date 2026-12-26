---
slug: php-extract-overwrites-variables
title: "extract() on request data or an array of options overwrites variables in the current scope"
type: security
status: released
wordpress: {}
source: "https://www.php.net/manual/en/function.extract.php"
summary: "extract( $_POST ) or extract( $atts ) creates one variable per array key, so a request can overwrite $is_admin, $path or any other variable that is already in scope."
fix: "Read the keys you need one by one, or use shortcode_atts() and wp_parse_args() and keep the result in an array."
aliases: ["extract", "extract POST", "extract shortcode atts", "variable overwrite", "EXTR_SKIP", "extract($_GET)", "register_globals"]
signals:
  - match: '(?<!->\s{0,4}|::\s{0,4}|function\s{1,8})\bextract\s*\(\s*(?:wp_unslash\s*\(\s*)?\$_(?:POST|GET|REQUEST|COOKIE)\b(?![^;]{0,120}EXTR_PREFIX_ALL)'
    class: certain
    language: php
    stripStrings: true
updated: 2026-12-26
---

## Why

`extract()` turns array keys into local variables. With data from a request that gives the visitor control over variable names. Without a flag, existing variables are overwritten, so a field named `is_admin` or `template` can change what the code does later in the function. It also makes the code hard to read and to check by tools, because variables appear without being assigned. `EXTR_SKIP` and a prefix reduce the harm, but do not remove the need to validate each value. In shortcodes and templates models often write `extract( shortcode_atts( ... ) )`; the same advice holds there, since the variable names then depend on the defaults array only, but explicit keys are clearer and safer.

## Wrong

```php
<?php
add_action( 'admin_post_acme_delete', 'acme_handle_delete' );

function acme_handle_delete() {
	check_admin_referer( 'acme_delete' );
	$is_admin = current_user_can( 'manage_options' );
	extract( $_POST ); // A field "is_admin" with value 1 replaces the check.
	if ( $is_admin ) {
		acme_delete_named( $name );
	}
}
```

## Right

```php
<?php
add_action( 'admin_post_acme_delete', 'acme_handle_delete' );

function acme_handle_delete() {
	check_admin_referer( 'acme_delete' );
	if ( ! current_user_can( 'manage_options' ) ) {
		wp_die( '', 403 );
	}
	$name = isset( $_POST['name'] ) ? sanitize_text_field( wp_unslash( $_POST['name'] ) ) : '';
	acme_delete_named( $name );
}
```

## Test

Post `is_admin=1` as a user without the capability. Send a valid `acme_delete` nonce with it. The wrong code runs the delete; the right one answers 403. In PHP, `$a = 0; extract( array( 'a' => 1 ) ); var_dump( $a );` prints int(1).

## Applies to

Any use of `extract()` on `$_GET`, `$_POST`, `$_REQUEST`, `$_COOKIE`, decoded JSON or option arrays that can be changed by a user.
