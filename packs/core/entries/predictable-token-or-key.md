---
slug: predictable-token-or-key
title: "Tokens, reset keys and download links made with rand(), md5() or the time"
type: security
status: released
topic: secrets
wordpress: {}
source: "https://developer.wordpress.org/reference/functions/wp_generate_password/"
summary: "A token that is built from rand(), mt_rand(), uniqid(), md5() of the time or an ID can be guessed. Make secrets from random bytes, store only a hash, and compare with hash_equals()."
fix: "Create the token with wp_generate_password( 32, false ) or bin2hex( random_bytes( 32 ) ), store hash( sha256 ) of it with an expiry, and compare with hash_equals()."
aliases: ["rand token", "mt_rand token", "uniqid token", "md5 time token", "random_bytes wordpress", "wp_generate_password", "hash_equals", "secure random key", "download link token", "magic link token", "password reset key own", "predictable token"]
updated: 2026-12-20
---

## Why

A secret link, an invite code or an API key is only as strong as the way it is made. `rand()`, `mt_rand()` and `uniqid()` are not meant for secrets, and `md5( time() )` or `md5( $user_id )` can be rebuilt by anyone who knows roughly when it was made. `wp_generate_password( 32, false )` uses a secure random source, and so does `random_bytes()`. A second rule is to keep only a hash of the token in the database, the same way core does for password reset keys, so that a leaked table does not leak working links. Add an expiry, and delete the token after use. When you compare a token with a string, use `hash_equals()`, which takes the same time whatever the input, and not `==`: PHP's loose comparison also treats some different strings as equal (see the entry on loose comparison).

## Wrong

```php
<?php
$token = md5( $user_id . time() );
update_user_meta( $user_id, 'acme_invite', $token );
// later
if ( $_GET['t'] == get_user_meta( $user_id, 'acme_invite', true ) ) {
	acme_accept_invite( $user_id );
}
```

## Right

```php
<?php
$token = wp_generate_password( 32, false );
update_user_meta( $user_id, 'acme_invite', array(
	'hash'    => hash( 'sha256', $token ),
	'expires' => time() + DAY_IN_SECONDS,
) );
// later
$saved = get_user_meta( $user_id, 'acme_invite', true );
$given = hash( 'sha256', sanitize_text_field( wp_unslash( $_GET['t'] ?? '' ) ) );
if ( is_array( $saved ) && $saved['expires'] > time() && hash_equals( $saved['hash'], $given ) ) {
	delete_user_meta( $user_id, 'acme_invite' );
	acme_accept_invite( $user_id );
}
```

## Test

Build the link, then try a token made with the same recipe for the same second (`md5( $user_id . time() )`). The wrong version accepts that guessed value. The right version refuses it, and refuses the real token a second time.

## Applies to

Invite links, download links, API keys, unsubscribe links and any value that opens something without a login. OWASP Top 10: cryptographic failures and authentication failures.
