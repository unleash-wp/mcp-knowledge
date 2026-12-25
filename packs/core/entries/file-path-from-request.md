---
slug: file-path-from-request
title: "File path built from request input"
type: security
status: released
wordpress:
  min: "3.6"
source: "https://developer.wordpress.org/reference/functions/validate_file/"
summary: "include, readfile or file_get_contents with a path that contains request input can reach files outside the intended folder, and include can run them as PHP."
fix: "Map the request value to a file name through a fixed list, so that the input never becomes part of the path."
aliases: ["path traversal", "directory traversal", "local file inclusion", "LFI", "include $_GET", "path from request", "validate_file", "CWE-22", "CWE-98"]
signals:
  - match: '\b(?:include|require)(?:_once)?\b[^;]{0,120}\$_(?:GET|POST|REQUEST|COOKIE)\b'
    class: context
    language: php
    condition: "Does the path used by include or require contain the request value?"
  - match: '\b(?:readfile|file_get_contents|fopen|unlink)\s*\([^;]{0,120}\$_(?:GET|POST|REQUEST|COOKIE)\b'
    class: context
    language: php
    condition: "Does the path contain the request value without being checked against a fixed list?"
  - match: '\b(?:include|require)(?:_once)?\b\s*(?:\(\s*)?(?:(?:[\w\\:]+\s*\([^()]{0,80}\)|''[^''\n]{0,80}''|"[^"\n$]{0,80}"|_{0,2}[A-Z][A-Z0-9_]*|\$\w+)\s*\.\s*){0,5}\$_(?:GET|POST|REQUEST|COOKIE)\s*\[[^\]\n]{1,60}\]'
    class: certain
    language: php
    stripStrings: true
    unless: '\b(?:in_array|array_key_exists|preg_match|basename|sanitize_file_name|validate_file)\s*\(|\bswitch\s*\(|\bwhitelist|\ballowed|\bif\s*\((?!\s*(?:!\s*)?(?:isset|empty)\s*\(\s*\$_)[^{;]{0,300}\$_(?:GET|POST|REQUEST|COOKIE)|=\s*match\s*\(\s*\$_(?:GET|POST|REQUEST|COOKIE)|(?:===|!==|==|!=)\s*\$_(?:GET|POST|REQUEST|COOKIE)\b|\$_(?:GET|POST|REQUEST|COOKIE)\s*(?:\[[^\]\n]{1,60}\]\s*){1,4}(?:===|!==|==|!=)'
    unlessIn: function
  - match: '\b(?:include|require)(?:_once)?\b[^;\n]{0,80}"[^"\n$]{0,80}\{?\$(?!_)\w+'
    class: context
    language: php
    condition: "Does the variable in the path come from the request without being checked against a fixed list?"
    unless: '^(?![\s\S]*\$_(?:GET|POST|REQUEST|COOKIE))|\b(?:in_array|array_key_exists|validate_file)\s*\(|\bswitch\s*\('
    unlessIn: function
  - match: '\bunlink\s*\([^;\n]{0,120}\.\s*\$(?!_)\w+'
    class: context
    language: php
    condition: "Does the file name come from the request without basename() or a check against a fixed list?"
    unless: '^(?![\s\S]*\$_(?:GET|POST|REQUEST|COOKIE))|\b(?:in_array|array_key_exists|validate_file|basename|sanitize_file_name)\s*\('
    unlessIn: function
updated: 2026-12-24
---

## Why

A value such as `../../wp-config` moves the path out of the folder that the code was written for. With `include` the target runs as PHP, with `readfile` or `file_get_contents` its content is sent back. Appending `.php` or a prefix does not make this safe. `validate_file()` rejects `../` sequences and drive letters, but it still accepts an absolute path such as `/etc/hosts`, so it is not enough on its own. It also lets a stream wrapper through: core's own comment says that anchoring its checks keeps wrappers working, so `phar://` paths pass. `realpath()` returns `false` for such a path, but `file_exists()`, `is_file()` and `getimagesize()` accept it, and before PHP 8.0 that opened the archive and unserialized its metadata (see `unserialize-untrusted-data`).

## Wrong

```php
<?php
function acme_render_view() {
	include plugin_dir_path( __FILE__ ) . 'views/' . $_GET['view'] . '.php';
}
```

## Right

```php
<?php
function acme_render_view() {
	$views = array(
		'list' => 'list.php',
		'grid' => 'grid.php',
	);
	$view  = sanitize_key( wp_unslash( $_GET['view'] ?? 'list' ) );
	$file  = $views[ $view ] ?? $views['list'];
	include plugin_dir_path( __FILE__ ) . 'views/' . $file;
}
```

## Test

Request the page with `view` set to a name that is not in the list and to a value with `../` in it. The right version shows the list view each time. The wrong version tries to open a file outside `views/`.

## Applies to

`include`, `require`, `readfile`, `file_get_contents`, `fopen`, `unlink`, `copy` and `ZipArchive` calls whose path contains input from a request, a database value that users can edit or a file name inside an archive. If the file name must come from the user, compare `realpath()` of the result with `trailingslashit( realpath( $base ) )` and refuse anything that does not start with it, so that `/path/views-evil` does not pass as `/path/views`, and refuse a `false` result of `realpath()` instead of continuing with it. Refuse any value that contains `://`.
