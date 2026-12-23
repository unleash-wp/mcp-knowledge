---
slug: oauth-callback-state-and-redirect
title: "OAuth callback in a plugin: no state check, redirect_uri from the request, tokens in the log"
type: security
status: released
topic: permissions
wordpress: {}
source: "https://www.rfc-editor.org/rfc/rfc9700"
summary: "A callback that takes code from the URL without a one-time state tied to the logged-in user lets an attacker connect their own account to the site, and a redirect_uri or return address read from the request can send the code to another host."
fix: "Store a random state for the user before the redirect and delete it on first use, fix redirect_uri in code, check the capability, and never log the response."
aliases: ["OAuth state parameter", "OAuth callback", "oauth redirect_uri", "authorization code leak", "connect account callback", "admin-post callback", "OAuth CSRF", "login with provider", "token in error_log", "CWE-352"]
updated: 2026-12-20
---

## Why

The callback address of a plugin is a normal URL that anyone can send to an admin. Without a check, a link with the attacker's own `code` makes the site store the attacker's account as its connection, or hands the admin's session to the attacker's flow. RFC 9700 (OAuth security best current practice, section 2.1) asks for one-time `state` values bound to the user agent, an exact `redirect_uri` match, and no open redirectors, because those leak codes and tokens.

Three habits break this in plugins. The callback does not compare `state`, or compares it with a value the attacker can also send. The `redirect_uri` for the token request, or a `return` address for the last redirect, is read from `$_GET`. Use `wp_safe_redirect()` for the last step (see `wp-redirect-with-user-input-use-wp-safe-redirect`). And a response with the token ends up in `error_log()` or a debug option (see `secrets-and-personal-data-in-logs`). An `admin-post.php` callback also needs a `current_user_can()` check.

## Wrong

```php
<?php
function acme_oauth_callback() {
	$response = wp_remote_post(
		'https://provider.example/oauth/token',
		array(
			'body' => array(
				'code'         => $_GET['code'],
				'redirect_uri' => $_GET['redirect_uri'], // Comes from the request.
			),
		)
	);
	error_log( print_r( $response, true ) ); // Writes the token to the log.
	update_option( 'acme_token', json_decode( wp_remote_retrieve_body( $response ) )->access_token );
	wp_redirect( $_GET['return'] );
	exit;
}
```

## Right

```php
<?php
add_action( 'admin_post_acme_oauth_callback', 'acme_oauth_callback' );

function acme_oauth_callback() {
	if ( ! current_user_can( 'manage_options' ) ) {
		wp_die( esc_html__( 'You are not allowed to do this.', 'acme' ), 403 );
	}
	$key  = 'acme_oauth_state_' . get_current_user_id(); // Saved as hash( 'sha256', $state ) before the redirect.
	$want = get_transient( $key );
	delete_transient( $key );
	// phpcs:disable WordPress.Security.NonceVerification.Recommended -- The one-time state replaces the nonce on a provider callback.
	$state = isset( $_GET['state'] ) ? sanitize_text_field( wp_unslash( $_GET['state'] ) ) : '';
	$code  = isset( $_GET['code'] ) ? sanitize_text_field( wp_unslash( $_GET['code'] ) ) : '';
	// phpcs:enable
	if ( ! is_string( $want ) || '' === $state || '' === $code || ! hash_equals( $want, hash( 'sha256', $state ) ) ) {
		wp_die( esc_html__( 'The sign-in could not be checked. Start again.', 'acme' ), 400 );
	}
	$response = wp_safe_remote_post(
		'https://provider.example/oauth/token',
		array(
			'timeout' => 15,
			'body'    => array(
				'grant_type'    => 'authorization_code',
				'code'          => $code,
				'redirect_uri'  => admin_url( 'admin-post.php?action=acme_oauth_callback' ),
				'client_id'     => ACME_OAUTH_ID,
				'client_secret' => ACME_OAUTH_SECRET,
			),
		)
	);
	$data     = json_decode( wp_remote_retrieve_body( $response ), true );
	if ( is_wp_error( $response ) || 200 !== wp_remote_retrieve_response_code( $response ) || empty( $data['access_token'] ) ) {
		wp_die( esc_html__( 'The provider did not accept the sign-in.', 'acme' ), 502 );
	}
	update_option( 'acme_oauth_token', $data['access_token'], false );
	wp_safe_redirect( admin_url( 'options-general.php?page=acme' ) );
	exit;
}
```

## Test

On a test site with a mock provider, start the flow and finish it: the token is saved. Open the callback with a wrong `state`: status 400 and no token. Reload the finished callback URL: 400, because the state was used once. Add `redirect_uri` and `return` parameters that name another host: both are ignored. The log has no token.

## Applies to

Plugins that connect a site to a provider (mail, social, analytics, storage) through authorization code flow. The start of the flow must create the state with `wp_generate_password( 32, false )`, store `hash( 'sha256', $state )` in a transient of about ten minutes, and send the plain state to the provider. RFC 9700 recommends PKCE for server-side clients too (2.1.1), so use it when the provider supports it. Keep the scope of the token small and check its lifetime. When the provider is used to log in, never link the account to a WordPress user by an email address the provider has not confirmed. The client secret belongs in a constant, see `hardcoded-api-keys-secrets`.
