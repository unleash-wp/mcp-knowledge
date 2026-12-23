---
slug: account-change-without-reauth
title: "Changing a user's email or password in code without the current password, and keeping old sessions alive"
type: security
status: released
topic: users-and-roles
wordpress:
  min: "4.9"
source: "https://developer.wordpress.org/reference/functions/wp_update_user/"
summary: "A handler that passes a new user_email or user_pass to wp_update_user() for the logged-in user lets anyone holding a session take over the account for good; after an email change other sessions also stay valid."
fix: "Check the current password with wp_check_password() first, then update, then end the other sessions with wp_destroy_other_sessions() after an email change."
aliases: ["account takeover", "change email without password", "change password without current password", "wp_update_user user_email", "wp_update_user user_pass", "wp_destroy_other_sessions", "log out everywhere else", "session fixation", "profile update ajax", "reauthentication", "CWE-620"]
updated: 2026-12-20
---

## Why

A logged-in browser is not the account owner. A stolen cookie, a laptop left open or an injected script can call a profile handler. If that handler sets a new email, the attacker can use the reset link on the new address and owns the account even after the victim's session ends. The cookies of other devices stay valid after an email change until `wp_destroy_other_sessions()` runs. A new password does the same takeover, but it ends other logins by itself. So an email or password change asks for something only the owner knows, the current password.

Core's own profile screen shows the pattern. For an email change it does not switch the address at once: `send_confirmation_on_profile_email()` (`wp-includes/user.php`, hooked to `personal_options_update`) stores the new address in `_new_email` and mails a confirmation link to it. `wp_update_user()` also mails a notice to the old address (filter `send_email_change_email`, default true) and a notice about a new password (`send_password_change_email`). Every auth cookie carries a part of the password hash (`wp_generate_auth_cookie()` and `wp_validate_auth_cookie()` in `wp-includes/pluggable.php`), so a new password ends the other logins by itself, and `wp_update_user()` only reissues the cookie of the current session. An email change does not touch the cookies: other sessions stay valid until the "Log Out Everywhere Else" button, which calls `WP_Session_Tokens::destroy_others()` (`wp_ajax_destroy_sessions()`), or your own `wp_destroy_other_sessions()`. Neither the profile screen nor the REST users route asks for the current password, so code of your own must.

Do not turn off the two notice filters. Changing the account of another user needs `current_user_can( 'edit_user', $id )`.

## Wrong

```php
<?php
register_rest_route(
	'acme/v1',
	'/email',
	array(
		'methods'             => 'POST',
		'permission_callback' => 'is_user_logged_in',
		'callback'            => static function ( WP_REST_Request $request ) {
			$result = wp_update_user(
				array(
					'ID'         => get_current_user_id(),
					'user_email' => sanitize_email( $request['email'] ),
				)
			);
			return is_wp_error( $result ) ? $result : rest_ensure_response( array( 'ok' => true ) );
		},
	)
);
```

## Right

```php
<?php
register_rest_route(
	'acme/v1',
	'/email',
	array(
		'methods'             => 'POST',
		'permission_callback' => 'is_user_logged_in',
		'args'                => array(
			'email'            => array(
				'type'     => 'string',
				'required' => true,
			),
			'current_password' => array(
				'type'     => 'string',
				'required' => true,
			),
		),
		'callback'            => static function ( WP_REST_Request $request ) {
			$user = wp_get_current_user();
			if ( ! wp_check_password( $request['current_password'], $user->user_pass, $user->ID ) ) {
				return new WP_Error( 'acme_wrong_password', __( 'The current password is not correct.', 'acme' ), array( 'status' => 403 ) );
			}
			$email = sanitize_email( $request['email'] );
			if ( ! is_email( $email ) ) {
				return new WP_Error( 'acme_bad_email', __( 'This email address cannot be used.', 'acme' ), array( 'status' => 400 ) );
			}
			$result = wp_update_user(
				array(
					'ID'         => $user->ID,
					'user_email' => $email,
				)
			);
			if ( is_wp_error( $result ) ) {
				return new WP_Error( 'acme_bad_email', __( 'This email address cannot be used.', 'acme' ), array( 'status' => 400 ) );
			}
			wp_destroy_other_sessions();
			return rest_ensure_response( array( 'ok' => true ) );
		},
	)
);
```

## Test

Call the route with a wrong `current_password`: it returns 403 and the address is unchanged. Call it with the right one: the address changes and the old address gets the core notice mail. Log in a second time in another browser, change the email in the first, and reload the second: it is logged out. Use a test account. Taken addresses make `wp_update_user()` return an error; pass it on with the same message so the route does not tell which addresses exist.

## Applies to

Plugins with front-end profile forms, account pages, REST or AJAX profile routes. Also any code that lets a user change a password: ask for the current password there too. Limit the number of tries on the route, because it checks a password; see `login-or-code-check-without-attempt-limit`.
