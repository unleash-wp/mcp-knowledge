---
slug: jwt-bearer-token-in-rest-route
title: "Checking a JWT in a plugin REST route: alg from the token, a key in the code, no exp or aud, token in the URL"
type: security
status: released
topic: rest-api
wordpress: {}
source: "https://www.rfc-editor.org/rfc/rfc8725"
summary: "A permission callback that trusts the alg header, signs with a key written in the code, skips exp and aud, or reads the token from a query parameter lets a forged or leaked token act as a user."
fix: "Fix one algorithm in code, take the key from a wp-config.php constant, check exp, iss, aud and the user, compare with hash_equals(), and read the token from the Authorization header only."
aliases: ["JWT", "JSON web token", "alg none", "jwt secret in code", "bearer token rest route", "jwt exp aud", "token in query string", "jwt permission_callback", "HS256", "jwt-auth plugin", "CWE-347"]
updated: 2026-12-20
---

## Why

A JWT is a claim that the caller says is signed, so the route must prove the signature itself. Four habits break that. The `alg` header is chosen by the sender, so code that follows it can be talked into `none` (no signature). A secret written in the plugin file is known to everyone who has the code. A token without `exp` or `aud` never ends and works on any service that shares the key. A token in the URL ends up in server logs, browser history and referrer headers.

RFC 8725 says the application fixes the algorithm and checks that the header matches it (3.1, 3.2), and validates issuer, subject and audience (3.8, 3.9). OWASP API2:2023 lists accepted `alg` none and unchecked expiry as flaws. Core has no JWT. Application Passwords (`wp_authenticate_application_password()`, since 5.6) and cookie plus nonce cover most routes, so first ask whether a token is needed. Keep the secret in a constant (see `hardcoded-api-keys-secrets`), made from random bytes (see `predictable-token-or-key`).

## Wrong

```php
<?php
function acme_token_permission( WP_REST_Request $request ) {
	$parts  = explode( '.', (string) $request->get_param( 'token' ) ); // Token in the URL.
	$header = json_decode( base64_decode( $parts[0] ), true );
	$claims = json_decode( base64_decode( $parts[1] ), true );
	if ( 'none' === $header['alg'] || acme_signature_ok( $parts, 'secret123' ) ) { // Trusts alg, key in code.
		wp_set_current_user( $claims['sub'] );
		return true;
	}
	return false;
}
```

## Right

```php
<?php
// phpcs:disable WordPress.PHP.DiscouragedPHPFunctions.obfuscation_base64_decode, WordPress.PHP.DiscouragedPHPFunctions.obfuscation_base64_encode -- JWT is base64url by specification.
function acme_jwt_user( $token ) {
	$p = explode( '.', $token );
	if ( 3 !== count( $p ) || ! defined( 'ACME_JWT_SECRET' ) || strlen( ACME_JWT_SECRET ) < 32 ) {
		return null;
	}
	$header = json_decode( base64_decode( strtr( $p[0], '-_', '+/' ) ), true );
	if ( ! isset( $header['alg'] ) || 'HS256' !== $header['alg'] ) {
		return null;
	}
	$mac = rtrim( strtr( base64_encode( hash_hmac( 'sha256', $p[0] . '.' . $p[1], ACME_JWT_SECRET, true ) ), '+/', '-_' ), '=' );
	$c   = json_decode( base64_decode( strtr( $p[1], '-_', '+/' ) ), true );
	if ( ! hash_equals( $mac, $p[2] ) || ! isset( $c['exp'], $c['iss'], $c['aud'], $c['sub'] )
		|| ! is_int( $c['exp'] ) || $c['exp'] < time() || home_url() !== $c['iss'] || 'acme-rest' !== $c['aud'] ) {
		return null;
	}
	$user = get_userdata( (int) $c['sub'] );
	return $user ? $user : null;
}
// phpcs:enable

function acme_token_permission( WP_REST_Request $request ) {
	$auth = (string) $request->get_header( 'authorization' );
	$user = 0 === strpos( $auth, 'Bearer ' ) ? acme_jwt_user( substr( $auth, 7 ) ) : null;
	if ( ! $user ) {
		return new WP_Error( 'acme_unauthorized', __( 'The token is missing or not valid.', 'acme' ), array( 'status' => 401 ) );
	}
	wp_set_current_user( $user->ID );
	return current_user_can( 'edit_posts' );
}
```

## Test

With a test secret, build tokens in a script. A good one passes. Each of these gets 401: header `{"alg":"none"}` with an empty signature, `alg` `HS512`, a changed payload, an `exp` in the past, another `aud`. A token sent as `?token=` is ignored. Never use a production secret.

## Applies to

Plugins that issue or accept their own tokens for REST routes, apps or headless front ends. Keep tokens short-lived and add `nbf` if you issue them ahead of time. To end tokens after a password change, compare `iat` with a user meta value that you update then. A key change needs a `kid` in the header, or old tokens fail at once. A maintained library that fixes the algorithm is fine too; the checks stay the same.
