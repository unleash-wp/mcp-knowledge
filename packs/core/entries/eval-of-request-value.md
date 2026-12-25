---
slug: eval-of-request-value
title: "eval() on a value from the request or the database"
type: security
status: released
wordpress: {}
source: "https://www.php.net/manual/en/function.eval.php"
summary: "eval() runs a string as PHP code, so a value from the request, an option or a remote response lets the sender run any code on the server."
fix: "Remove eval(); use data (JSON or an array) plus a fixed list of allowed actions, and map the value to a function you wrote."
aliases: ["eval", "run php code from a setting", "execute php from text field", "code injection", "dynamic code", "create_function"]
signals:
  - match: '(?<![\w>$:])eval\s*\(\s*(?:(?:wp_unslash|stripslashes|base64_decode|urldecode|trim|gzinflate)\s*\(\s*){0,3}\$_(?:GET|POST|REQUEST|COOKIE)\b'
    class: certain
    language: php
    stripStrings: true
    unless: '\bif\s*\((?!\s*(?:!\s*)?(?:isset|empty)\s*\(\s*\$_)[^{;]{0,300}\$_(?:GET|POST|REQUEST|COOKIE)|=\s*match\s*\(\s*\$_(?:GET|POST|REQUEST|COOKIE)'
    unlessIn: function
  - match: '(?<![\w>$:])call_user_func(?:_array)?\s*\(\s*(?:wp_unslash\s*\(\s*)?\$_(?:GET|POST|REQUEST|COOKIE)\s*\['
    class: certain
    language: php
    stripStrings: true
    unless: '\bif\s*\((?!\s*(?:!\s*)?(?:isset|empty)\s*\(\s*\$_)[^{;]{0,300}\$_(?:GET|POST|REQUEST|COOKIE)|=\s*match\s*\(\s*\$_(?:GET|POST|REQUEST|COOKIE)'
    unlessIn: function
  - match: '(?<![\w>$:])call_user_func(?:_array)?\s*\(\s*(?:wp_unslash\s*\(\s*)?\$_(?:GET|POST|REQUEST|COOKIE)\s*\['
    class: context
    language: php
    stripStrings: true
    condition: "Does the callback name come from the request without a fixed list of allowed names?"
  - match: '(?<![\w>$:])eval\s*\('
    class: context
    language: php
    stripStrings: true
    condition: "Can any part of the evaluated string come from the request, an option, a file or a remote response?"
updated: 2026-12-24
---

## Why

The PHP manual calls `eval()` very dangerous because it runs any string as code, and says its use is discouraged. A value from the request, a stored option or a response from another server that reaches `eval()` gives its sender the full rights of the plugin. Escaping or `sanitize_text_field()` does not help, since the text is meant to be code. A nonce or a capability check only limits who can send it. Replace the string with data: a fixed list of allowed operations, chosen by a key from the request, each one a function you wrote.

The same holds in the browser. `eval()` and `new Function()` run text as JavaScript, so text from the address bar, from a `message` event or from a server answer then runs with the rights of the visitor. Read data with `JSON.parse()` and pick a function from an object you wrote.

## Wrong

```php
<?php
add_action( 'wp_ajax_acme_run', function () {
	eval( wp_unslash( $_POST['code'] ) );
} );
```

## Right

```php
<?php
add_action( 'wp_ajax_acme_run', function () {
	check_ajax_referer( 'acme_run' );
	if ( ! current_user_can( 'manage_options' ) ) {
		wp_send_json_error( null, 403 );
	}
	$actions = array( 'flush' => 'acme_flush_cache' );
	$key     = sanitize_key( $_POST['task'] ?? '' );
	if ( ! isset( $actions[ $key ] ) ) {
		wp_send_json_error( null, 400 );
	}
	wp_send_json_success( call_user_func( $actions[ $key ] ) );
} );
```

## Test

Search the code for `eval(`. None may remain, or every one must take a string you wrote yourself. Send an unknown task key to the handler and expect a 400 answer.

## Applies to

All PHP code. Also look at `create_function()` (removed in PHP 8) and `preg_replace()` with the removed `e` modifier. Template engines that compile to PHP need the same care for the template text.
