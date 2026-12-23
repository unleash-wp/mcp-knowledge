---
slug: login-form-reveals-whether-account-exists
title: "Custom login or reset form that tells apart unknown user and wrong password"
type: security
status: released
wordpress: {}
source: "https://developer.wordpress.org/reference/hooks/login_errors/"
summary: "Core's own login screen answers differently for an unknown username and a wrong password, and its reset form says there is no account; a plugin form that passes these messages on lets anyone test which names and addresses are registered."
fix: "Answer with one message for every failed login and one message for every reset request, whether or not the account exists."
aliases: ["user enumeration", "username enumeration", "invalid_username", "incorrect_password", "invalidcombo", "login_errors", "retrieve_password", "custom login form ajax", "account exists message", "lost password form"]
updated: 2026-12-20
---

## Why

The login screen of WordPress returns the error `invalid_username` ("The username ... is not registered on this site") when the name is unknown and `incorrect_password` when the name is right and the password is wrong. The reset form answers "There is no account with that username or email address" for an unknown value. A plugin that builds its own form and prints `$user->get_error_message()` gives the same information to anyone, who can then test a list of names or addresses and learn which accounts exist, as a first step to guessing passwords or to phishing. Use one wording for every failure of the login, and for the reset request show the same confirmation whatever `retrieve_password()` returns. On the core screen the filter `login_errors` can replace the text. Keep the real reason in your own log if you need it, without the password.

## Wrong

```php
<?php
add_action( 'wp_ajax_nopriv_acme_login', 'acme_ajax_login' );

function acme_ajax_login() {
	$user = wp_signon(
		array(
			'user_login'    => sanitize_user( wp_unslash( $_POST['log'] ?? '' ) ),
			'user_password' => wp_unslash( $_POST['pwd'] ?? '' ),
		),
		is_ssl()
	);
	if ( is_wp_error( $user ) ) {
		wp_send_json_error( array( 'message' => wp_strip_all_tags( $user->get_error_message() ) ), 401 );
	}
	wp_send_json_success();
}
```

## Right

```php
<?php
add_action( 'wp_ajax_nopriv_acme_login', 'acme_ajax_login' );
add_action( 'wp_ajax_nopriv_acme_reset', 'acme_ajax_reset' );

function acme_ajax_login() {
	check_ajax_referer( 'acme_login' );
	$user = wp_signon(
		array(
			'user_login'    => sanitize_user( wp_unslash( $_POST['log'] ?? '' ) ),
			'user_password' => wp_unslash( $_POST['pwd'] ?? '' ),
		),
		is_ssl()
	);
	if ( is_wp_error( $user ) ) {
		wp_send_json_error( array( 'message' => __( 'The username or password is not correct.', 'acme' ) ), 401 );
	}
	wp_send_json_success();
}

function acme_ajax_reset() {
	check_ajax_referer( 'acme_reset' );
	retrieve_password( sanitize_text_field( wp_unslash( $_POST['user_login'] ?? '' ) ) );
	wp_send_json_success( array( 'message' => __( 'If this account exists, we sent a link to its email address.', 'acme' ) ) );
}
```

## Test

Log in once with an unknown name and once with a known name and a wrong password: both answers must be identical, also in the HTTP status. Request a reset for a known and an unknown name: same text.

## Applies to

Plugins with their own login, registration or password reset forms, in AJAX handlers, REST routes and shortcodes. The core screen `wp-login.php` keeps its own texts unless `login_errors` is used. Response times can still differ; do not add the reason to the page in any other way.
