---
slug: superglobal-without-sanitize
title: "Request value used or stored without sanitizing"
type: security
status: released
wordpress:
  min: "3.6"
source: "https://developer.wordpress.org/apis/security/sanitizing/"
summary: "Values from $_POST, $_GET, $_REQUEST and $_COOKIE must be unslashed and sanitized with a function that matches their type before they are stored or used."
fix: "Use wp_unslash() and a matching sanitizer such as sanitize_text_field() or absint() when reading the value."
aliases: ["sanitize input", "sanitize_text_field", "form data", "$_POST sanitize", "user input", "request data", "frontend form"]
signals:
  - match: '\$\w{1,40}\s*=\s*\$_(?:POST|GET|REQUEST|COOKIE)\s*\['
    class: context
    language: php
    condition: "Does the variable reach a query, an option, a file path or output without a sanitizer or a type cast?"
  - match: '\b(?:(?:update_option|add_option)\s*\([^;(),]{0,100}(?:\([^()]{0,40}\)[^;(),]{0,40})?,|(?:update_post_meta|add_post_meta|update_user_meta|add_user_meta)\s*\([^;(),]{0,100}(?:\([^()]{0,40}\)[^;(),]{0,40})?,[^;(),]{0,100}(?:\([^()]{0,40}\)[^;(),]{0,40})?,)\s*\$_(?:POST|GET|REQUEST|COOKIE)\s*(?:\[[^\]\n]{1,80}\]\s*){1,4}(?=[,)]|\?\?)'
    class: certain
    language: php
updated: 2026-12-20
---

## Why

Everything in `$_POST`, `$_GET`, `$_REQUEST` and `$_COOKIE` comes from the visitor. A nonce proves where the request came from, not what the values contain. WordPress adds slashes to these arrays, so `wp_unslash()` comes first. Then pick the sanitizer for the type: `sanitize_text_field()` for a single line, `sanitize_textarea_field()` for several lines, `absint()` for IDs, `sanitize_email()` for addresses, `sanitize_key()` for keys and `wp_kses_post()` where limited HTML is allowed. Sanitizing on input does not replace escaping on output. A value can also arrive as an array (`name[]=x`): `sanitize_text_field()` turns it into an empty string, but `trim()`, `esc_url_raw()` and most string functions throw a TypeError, so test `is_string()` first.

## Wrong

```php
<?php
update_option( 'acme_greeting', $_POST['greeting'] );
```

## Right

```php
<?php
add_action( 'admin_post_acme_save', function () {
	check_admin_referer( 'acme_save' );
	if ( ! current_user_can( 'manage_options' ) ) {
		wp_die( esc_html__( 'You are not allowed to do this.', 'acme' ), '', array( 'response' => 403 ) );
	}
	update_option( 'acme_greeting', sanitize_text_field( wp_unslash( $_POST['greeting'] ?? '' ) ) );
	wp_safe_redirect( admin_url( 'options-general.php?page=acme' ) );
	exit;
} );
```

## Test

Submit a value such as `<b>x</b><script>alert(1)</script>` through the form and read the stored option or meta value. Tags must be gone.

## Applies to

Every read of a request array in plugin and theme code. An integer cast is enough for values that are numbers by design. Values that you only compare against a fixed list need the list check instead.
