---
slug: command-execution-from-request
title: "Shell command built from a request value"
type: security
status: released
wordpress: {}
source: "https://www.php.net/manual/en/function.escapeshellarg.php"
summary: "A value from the request that is joined into shell_exec(), exec(), system() or passthru() lets the sender run commands on the server."
fix: "Do not call a shell for work WordPress or PHP can do; if a command is unavoidable, pass only fixed options and wrap every variable part in escapeshellarg()."
aliases: ["command injection", "shell_exec", "exec", "system", "passthru", "run a command", "convert image with imagemagick command"]
signals:
  - match: '(?<![\w>:$])(?:shell_exec|exec|system|passthru|popen|proc_open)\s*\(\s*(?:(?:''[^''\n]{0,100}''|\"[^\"\n$]{0,100}\"|_{0,2}[A-Z][A-Z0-9_]*)\s*\.\s*){0,3}(?:(?:wp_unslash|stripslashes|trim|urldecode)\s*\(\s*){0,2}\$_(?:GET|POST|REQUEST|COOKIE)\s*\['
    class: certain
    language: php
    stripStrings: true
    unless: '\b(?:in_array|array_key_exists|preg_match)\s*\(|\bswitch\s*\(|\bescapeshell(?:arg|cmd)\s*\(|\bif\s*\((?!\s*(?:!\s*)?(?:isset|empty)\s*\(\s*\$_)[^{;]{0,300}\$_(?:GET|POST|REQUEST|COOKIE)|=\s*match\s*\(\s*\$_(?:GET|POST|REQUEST|COOKIE)|(?:===|!==|==|!=)\s*\$_(?:GET|POST|REQUEST|COOKIE)\b|\$_(?:GET|POST|REQUEST|COOKIE)\s*(?:\[[^\]\n]{1,60}\]\s*){1,4}(?:===|!==|==|!=)'
    unlessIn: function
  - match: '`[^`\n]{0,150}\$_(?:GET|POST|REQUEST|COOKIE)\b[^`\n]{0,150}`'
    class: certain
    language: php
    stripStrings: true
    unless: '\bif\s*\((?!\s*(?:!\s*)?(?:isset|empty)\s*\(\s*\$_)[^{;]{0,300}\$_(?:GET|POST|REQUEST|COOKIE)|=\s*match\s*\(\s*\$_(?:GET|POST|REQUEST|COOKIE)|(?:===|!==|==|!=)\s*\$_(?:GET|POST|REQUEST|COOKIE)\b|\$_(?:GET|POST|REQUEST|COOKIE)\s*(?:\[[^\]\n]{1,60}\]\s*){1,4}(?:===|!==|==|!=)'
    unlessIn: function
  - match: '(?<![\w>:$])(?:shell_exec|exec|system|passthru|popen|proc_open)\s*\('
    class: context
    language: php
    stripStrings: true
    condition: "Does any part of the command come from the request, a file name or the database without escapeshellarg()?"
    unless: '\bescapeshell(?:arg|cmd)\s*\('
    unlessIn: call
updated: 2026-12-20
---

## Why

A shell reads a whole line and treats characters such as `;`, `|`, `&` and the backtick as the start of a new command. If a request value is part of that line, the sender decides what runs, with the rights of the web server. The PHP manual describes `escapeshellarg()` as the way to pass a value as one quoted argument to shell functions. Better still is no shell at all: WordPress has `wp_get_image_editor()` for images and the file system functions for files. A nonce or a capability check does not make the value safe, it only limits who can send it.

## Wrong

```php
<?php
function acme_convert() {
	shell_exec( 'convert ' . $_POST['file'] . ' out.png' );
}
```

## Right

```php
<?php
function acme_thumb() {
	check_ajax_referer( 'acme_thumb' );
	$id = absint( $_POST['id'] ?? 0 );
	if ( ! current_user_can( 'edit_post', $id ) ) {
		wp_send_json_error( null, 403 );
	}
	$editor = wp_get_image_editor( (string) get_attached_file( $id ) );
	if ( is_wp_error( $editor ) || is_wp_error( $editor->resize( 300, 300 ) ) ) {
		wp_send_json_error();
	}
	$saved = $editor->save();
	if ( is_wp_error( $saved ) ) {
		wp_send_json_error();
	}
	wp_send_json_success( array( 'file' => $saved['file'] ) );
}
```

## Test

Send a value that contains a space and a semicolon, such as `a.png; id`, to the handler on a test site. The right version never starts a process. If a command stays, the same value must reach the program as one single argument and nothing else may run.

## Applies to

`shell_exec()`, `exec()`, `system()`, `passthru()`, `popen()`, `proc_open()` and the backtick operator, in plugins, themes and WP-CLI commands. Some hosts disable these functions, so check `function_exists()` and never assume they run.
