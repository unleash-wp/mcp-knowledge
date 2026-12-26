---
slug: unserialize-untrusted-data
title: "unserialize() on data from a request"
type: security
status: released
wordpress:
  min: "3.6"
source: "https://www.php.net/manual/en/function.unserialize.php"
summary: "unserialize() can create objects of any loaded class, and their magic methods run. With data from a request, a cookie or a remote server that lets the sender choose which code runs."
fix: "Use json_decode() and validate the result. If you must unserialize, set allowed_classes to false. maybe_unserialize is not safer."
aliases: ["unserialize", "maybe_unserialize", "PHP object injection", "POP chain", "serialized data", "CWE-502"]
signals:
  - match: '\b(?:maybe_)?unserialize\s*\(\s*(?:(?:base64_decode|wp_unslash|stripslashes|urldecode|trim)\s*\(\s*){0,3}\$_(?:GET|POST|REQUEST|COOKIE)\b'
    class: certain
    language: php
    stripStrings: true
    unless: '\bhash_equals\s*\(|\bunserialize\s*\([^;]{0,300},\s*(?:array\s*\(|\[)|\bif\s*\((?!\s*(?:!\s*)?(?:isset|empty)\s*\(\s*\$_)[^{;]{0,300}\$_(?:GET|POST|REQUEST|COOKIE)|=\s*match\s*\(\s*\$_(?:GET|POST|REQUEST|COOKIE)'
    unlessIn: function
  - match: '\b(?:maybe_)?unserialize\s*\(\s*(?:(?:base64_decode|wp_unslash|stripslashes|urldecode|trim)\s*\(\s*){0,3}\$_(?:GET|POST|REQUEST|COOKIE)\b'
    class: context
    language: php
    condition: "Is the unserialized value taken from the request, even after base64_decode or wp_unslash, without a signature check first?"
    unless: 'allowed_classes[''\"]\s*=>\s*(?:false|array|\[)'
    unlessIn: call
  - match: '(?<!function )\b(?:maybe_)?unserialize\s*\(\s*(?:(?:base64_decode|wp_unslash|stripslashes|urldecode|trim)\s*\(\s*){0,3}\$(?!_)\w+(?![^;]{0,200}\ballowed_classes[''\"]\s*=>\s*(?:false|array|\[))'
    class: context
    language: php
    condition: "Does the variable come from the request or a cookie, without a signature check first?"
    unless: '^(?![\s\S]*(?:\$_(?:GET|POST|REQUEST|COOKIE)\b|->\s*get_param\s*\())|\bhash_equals\s*\('
    unlessIn: function
updated: 2026-12-26
---

## Why

A serialized string names classes. PHP builds those objects and calls methods such as `__wakeup()` and `__destruct()` on them. A plugin does not need a dangerous class of its own: any plugin, theme or library that is loaded can supply one, and chains of such calls have led to file deletion and code execution. `maybe_unserialize()` in WordPress calls `unserialize()` with no class restriction, so it is no safer. Reading a file can unserialize as well. Before PHP 8.0, a file function that accepts stream wrappers, such as `file_exists()`, `is_file()` or `getimagesize()`, given a `phar://` path unserialized the metadata of that archive without any call to `unserialize()`. PHP 8.0 stopped doing this automatically (see the PHP 8.0 incompatible changes), but `Phar::getMetadata()` still unserializes when called, and WordPress 7.2 still requires only PHP 7.4, so sites on 7.4 are affected. The archive needs a file on the server, which an upload can provide under a harmless name, so the defence is the one for paths: see `file-path-from-request`. Data that WordPress itself reads from options and meta comes from the database and is not the concern here.

## Wrong

```php
<?php
add_action( 'wp_ajax_acme_load_state', 'acme_load_state' );

function acme_load_state() {
	check_ajax_referer( 'acme_load_state' );
	$state = unserialize( base64_decode( $_POST['state'] ) );
	wp_send_json_success( $state );
}
```

## Right

```php
<?php
add_action( 'wp_ajax_acme_load_state', 'acme_load_state' );

function acme_load_state() {
	check_ajax_referer( 'acme_load_state' );
	$raw   = isset( $_POST['state'] ) && is_string( $_POST['state'] ) ? wp_unslash( $_POST['state'] ) : '';
	$state = json_decode( $raw, true );
	if ( ! is_array( $state ) ) {
		wp_send_json_error( null, 400 );
	}
	wp_send_json_success( array( 'page' => absint( $state['page'] ?? 1 ) ) );
}
```

## Test

Send a request whose `state` is a serialized object of a class that your site has loaded and that has a `__destruct()` method which logs a line. In the wrong version the line appears. In the right version the request answers 400 and nothing is logged.

## Applies to

Values from `$_GET`, `$_POST`, `$_COOKIE`, uploaded files and remote responses. When old stored data is serialized and must be read, use `unserialize( $data, array( 'allowed_classes' => false ) )`, which turns objects into `__PHP_Incomplete_Class` instead of running them.
