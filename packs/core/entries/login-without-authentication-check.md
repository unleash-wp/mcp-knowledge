---
slug: login-without-authentication-check
title: "wp_set_auth_cookie() called without verifying the user"
type: security
status: released
wordpress:
  min: "3.6"
source: "https://developer.wordpress.org/reference/functions/wp_signon/"
summary: "wp_set_auth_cookie() logs in whoever the ID names and checks nothing. A custom login that finds the user by email or ID and then calls it lets anyone sign in as that user."
fix: "Sign in with wp_signon(), which runs wp_authenticate() and the authenticate filters, and call wp_set_auth_cookie() only after a verified secret."
aliases: ["wp_set_auth_cookie", "wp_signon", "custom login", "login without password", "wp_set_current_user", "AJAX login", "authentication bypass", "magic link login"]
signals:
  - match: '\bwp_set_auth_cookie\s*\('
    class: context
    language: php
    stripStrings: true
    unless: '\b(?:wp_check_password|wp_authenticate|wp_signon|hash_equals)\b|\bcurrent_user_can\s*\(\s*(?:''\s*''|\"\s*\")\s*,'
    unlessIn: function
    condition: "Was a password or a one-time token checked for this user before the cookie is set?"
  - match: '\bwp_set_auth_cookie\s*\(\s*(?:(?:absint|intval)\s*\(\s*|\(int\)\s*)?\$_(?:GET|POST|REQUEST|COOKIE)\s*\['
    class: certain
    language: php
    stripStrings: true
    unless: '\b(?:wp_check_password|wp_authenticate|wp_signon|hash_equals)\b|\bcurrent_user_can\s*\(\s*(?:''\s*''|\"\s*\")\s*,|\bif\s*\((?!\s*(?:!\s*)?(?:isset|empty)\s*\(\s*\$_)[^{;]{0,300}\$_(?:GET|POST|REQUEST|COOKIE)|=\s*match\s*\(\s*\$_(?:GET|POST|REQUEST|COOKIE)'
    unlessIn: function
  - match: '\bwp_set_auth_cookie\s*\(\s*(?:(?:absint|intval)\s*\(\s*|\(int\)\s*)?\$_(?:GET|POST|REQUEST|COOKIE)\s*\['
    class: context
    language: php
    stripStrings: true
    condition: "Was the user proven to be this person, with a password, a one-time code or a signed token, before the cookie is set?"
contributors: ["WordPress Security Skills by Rizvi (MIT)"]
updated: 2026-12-20
---

## Why

`wp_set_auth_cookie( $user_id )` creates the session cookie for the user ID and does nothing else. It does not ask for a password. `wp_signon()` calls `wp_authenticate()`, so the `authenticate` filters run, which is where password checks, login limits and two-factor plugins hook in, and it sets the cookie only when they pass. A handler that does its own lookup and then sets the cookie skips all of that. If the user is found by an email address from the request, the email address alone is enough to sign in.

A public login also needs a limit on attempts, or passwords can be guessed without end. WordPress core does not count failed logins: `wp_authenticate()` fires `wp_login_failed` after each failure, which is where a limit counts, and the `authenticate` filter is where a limit refuses a request before the password is checked.

## Wrong

```php
<?php
add_action( 'wp_ajax_nopriv_acme_login', 'acme_login' );

function acme_login() {
	$user = get_user_by( 'email', sanitize_email( wp_unslash( $_POST['email'] ?? '' ) ) );
	if ( $user ) {
		wp_set_auth_cookie( $user->ID );
		wp_send_json_success();
	}
	wp_send_json_error( null, 401 );
}
```

## Right

```php
<?php
add_action( 'wp_ajax_nopriv_acme_login', 'acme_login' );

function acme_login() {
	$login    = isset( $_POST['log'] ) && is_string( $_POST['log'] ) ? sanitize_user( wp_unslash( $_POST['log'] ) ) : '';
	$password = isset( $_POST['pwd'] ) && is_string( $_POST['pwd'] ) ? wp_unslash( $_POST['pwd'] ) : '';
	$user     = wp_signon(
		array(
			'user_login'    => $login,
			'user_password' => $password,
			'remember'      => false,
		),
		is_ssl()
	);
	if ( is_wp_error( $user ) ) {
		wp_send_json_error( null, 401 );
	}
	wp_send_json_success();
}
```

## Test

Send the wrong version only an email address of an existing user, without a password. It answers with a session cookie. The right version answers 401 for a wrong password and 200 with a cookie only for the correct one. With a login limit plugin active, repeated wrong passwords are refused by it, which the wrong version never reaches.

## Applies to

Custom login forms, AJAX and REST logins, social login and magic links. Flows without a password may call `wp_set_auth_cookie()` after they verify a one-time token that is random, stored hashed, compared with `hash_equals()`, bound to the user, short-lived and deleted on use. Never pass the password through `sanitize_text_field()`: it changes characters.
