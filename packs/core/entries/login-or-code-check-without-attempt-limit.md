---
slug: login-or-code-check-without-attempt-limit
title: "Login, one-time code or PIN check without a limit on failed attempts"
type: security
status: released
wordpress: {}
source: "https://developer.wordpress.org/reference/hooks/authenticate/"
summary: "Core does not count failed logins, and a plugin check for a code or PIN that allows unlimited tries lets anyone guess a short secret."
fix: "Count each attempt in one conditional UPDATE before comparing, stop after a few tries, expire the code, store a keyed hash, and compare and delete it in one DELETE that must affect one row."
aliases: ["brute force login", "rate limit login", "lockout", "one time code", "verification code plugin", "pin check", "two factor code", "otp", "wp_login_failed", "authenticate filter", "limit login attempts"]
updated: 2026-12-20
---

## Why

A six digit code has one million values, which an automated client tries in minutes when nothing stops it. WordPress core keeps no count of failed attempts: the `authenticate` filter runs `wp_authenticate_username_password()` for every try, and `wp_login_failed` only announces the failure. So a plugin that adds a code, a PIN, a magic link answer or its own login form must bring the limit itself. The counter must be atomic. Reading the count, adding one and writing it back lets parallel requests all see the old value, so a burst passes the limit. Count in one conditional `UPDATE ... SET tries = tries + 1 WHERE tries < 5` and check that one row changed, before the comparison. Redeeming is a race too: two parallel requests with the right code would both succeed, so compare and delete in one `DELETE ... WHERE code_hash = %s` and require one affected row. Store a keyed hash with an expiry, never the code, and reset the counter when a new code is issued. Strangers can lock the code of a real user by failing on purpose, which is the price of the limit. Asking for new codes needs a limit of its own. A flow in steps has two more gaps: the code step can be called directly, with no proof that the password step passed, and a code check that takes the `user_id` from the request is not bound to the person who passed step one. Keep the passed step on the server, tied to the session or a one-time token, and test it in every later step. That proof from step one should be short-lived, single-use and counted by the same limit. Do not count by a header the sender chooses (see the entry `security-decision-on-request-header`).

## Wrong

```php
<?php
function acme_check_code( $user_id, $code ) {
	return get_user_meta( $user_id, 'acme_code', true ) === $code;
}
```

## Right

```php
<?php
function acme_issue_code( $user_id, $code ) {
	global $wpdb;
	$wpdb->query(
		$wpdb->prepare(
			'INSERT INTO %i (user_id, code_hash, expires, tries) VALUES (%d, %s, %d, 0)
			ON DUPLICATE KEY UPDATE code_hash = VALUES(code_hash), expires = VALUES(expires), tries = 0',
			$wpdb->prefix . 'acme_codes',
			$user_id,
			hash_hmac( 'sha256', (string) $code, wp_salt( 'auth' ) ),
			time() + 10 * MINUTE_IN_SECONDS
		)
	);
}

function acme_check_code( $user_id, $code ) {
	global $wpdb;
	$table = $wpdb->prefix . 'acme_codes';

	// Count the attempt first, in one statement.
	$counted = $wpdb->query(
		$wpdb->prepare( 'UPDATE %i SET tries = tries + 1 WHERE user_id = %d AND tries < 5 AND expires > %d', $table, $user_id, time() )
	);
	if ( 1 !== $counted ) {
		return new WP_Error( 'acme_no_attempt', __( 'Too many attempts or the code expired. Request a new code.', 'acme' ) );
	}

	// Compare and redeem in one statement.
	$redeemed = $wpdb->query(
		$wpdb->prepare(
			'DELETE FROM %i WHERE user_id = %d AND code_hash = %s AND expires > %d',
			$table,
			$user_id,
			hash_hmac( 'sha256', (string) $code, wp_salt( 'auth' ) ),
			time()
		)
	);
	if ( 1 !== $redeemed ) {
		return new WP_Error( 'acme_bad_code', __( 'The code is not valid.', 'acme' ) );
	}
	return true;
}
```

## Test

Send six wrong codes, then the right one: refused. Send the right code twice at the same time: only one succeeds. Send it after its expiry: refused.

## Applies to

Plugins that add a second factor, a code by mail or SMS, a PIN for a download or a custom login or reset form. The table needs a unique key on `user_id`. The `%i` placeholder needs WordPress 6.2 or later.
