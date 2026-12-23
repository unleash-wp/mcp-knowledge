---
slug: password-stored-with-own-hash
title: "Passwords or secrets stored with md5, sha1 or plain text in own tables"
type: security
status: released
topic: secrets
wordpress: {}
source: "https://developer.wordpress.org/reference/functions/wp_hash_password/"
summary: "A plugin that keeps its own passwords, PINs or access codes and hashes them with md5() or sha1() lets anyone with a copy of the table recover them in seconds. Use wp_hash_password() and wp_check_password(), and never store a secret that must be read back in plain text."
fix: "Store wp_hash_password( $secret ) and verify with wp_check_password(). For secrets that the plugin must send to another service, keep them in a constant or the environment, not in a front-end option."
aliases: ["md5 password", "sha1 password", "wp_hash_password", "wp_check_password", "store password in option", "plain text password database", "password_hash wordpress", "pin code hash", "access code storage", "hash user password own table"]
updated: 2026-12-20
---

## Why

Fast hashes such as `md5()` and `sha1()` are built to be quick, so a computer can try billions per second against a stolen table. `wp_hash_password()` uses a slow method that is made for passwords, adds a random salt and is updated by core when a better method arrives. `wp_check_password()` checks a value against the stored hash and also understands older hashes. Use them for any value that a person types to prove who they are: a PIN, a shared access code, a password for a protected download. Two more mistakes follow from the same idea. Do not save a password as plain text in an option so that you can show it back, and do not email it. For a key that your code must send to another service, the stored value has to be readable by the code, so keep it out of places users can read: a constant in `wp-config.php` or an environment value, and never in the REST API.

## Wrong

```php
<?php
update_option( 'acme_vault_code', md5( $_POST['code'] ) );
// later
if ( md5( $_POST['code'] ) === get_option( 'acme_vault_code' ) ) {
	acme_open_vault();
}
```

## Right

```php
<?php
function acme_save_vault_code() {
	check_admin_referer( 'acme_vault_code' );
	if ( ! current_user_can( 'manage_options' ) ) {
		wp_die( esc_html__( 'You are not allowed to do this.', 'acme' ), '', array( 'response' => 403 ) );
	}
	// Keep the password as typed: no sanitize_text_field(), it would change tags, %xx and spaces.
	$code = isset( $_POST['code'] ) ? wp_unslash( $_POST['code'] ) : '';
	if ( ! is_string( $code ) || '' === $code ) {
		wp_die( esc_html__( 'Enter a code.', 'acme' ), '', array( 'response' => 400 ) );
	}
	update_option( 'acme_vault_code', wp_hash_password( $code ), false );
}

function acme_vault_code_is_valid( $given ) {
	$hash = get_option( 'acme_vault_code', '' );
	return is_string( $given ) && '' !== $given && is_string( $hash ) && '' !== $hash && wp_check_password( $given, $hash );
}
```

## Test

Read the stored option after saving. The wrong version shows a 32 character md5 value that a lookup site resolves. The right version shows a salted hash that starts with a prefix and changes each time it is saved, and the check still passes for the right code.

## Applies to

Plugins and themes with their own gate, form or protected area. For user accounts, use core login and `wp_insert_user()`, which already hash. OWASP Top 10: cryptographic failures.
