---
slug: webhook-without-signature-check
title: "Incoming webhook accepted without a valid signature"
type: security
status: released
wordpress:
  min: "4.7"
source: "https://www.php.net/manual/en/function.hash-equals.php"
summary: "A webhook route that does not verify the sender's signature over the raw body lets anyone post fake events. Comparing with === or hashing re-encoded JSON are common ways to get it wrong."
fix: "Compute hash_hmac() over the raw body with the shared secret and compare with hash_equals() in the permission_callback."
aliases: ["webhook signature", "hash_equals", "hash_hmac", "HMAC verification", "webhook secret", "Stripe webhook", "payment webhook", "get_body"]
contributors: ["WordPress Security Skills by Rizvi (MIT)"]
updated: 2026-12-20
---

## Why

A webhook is a public URL that a provider calls. Without a check, anyone can send "payment received" or "subscription cancelled". Providers sign the exact bytes they send, so the check has to hash `$request->get_body()`. Decoding the JSON and encoding it again changes key order, spacing or escaping and gives another hash, which leads people to switch the check off. The result must be compared with `hash_equals()`, which takes the same time wherever the strings differ. `===` leaks that timing. If the secret is empty or missing, anyone can compute the signature, so an empty secret must reject the request.

## Wrong

```php
<?php
register_rest_route(
	'acme/v1',
	'/webhook',
	array(
		'methods'             => 'POST',
		'callback'            => 'acme_handle_webhook',
		'permission_callback' => 'acme_webhook_permission',
	)
);

function acme_webhook_permission( WP_REST_Request $request ) {
	$expected = hash_hmac( 'sha256', wp_json_encode( $request->get_json_params() ), ACME_WEBHOOK_SECRET );
	return $expected === $request->get_header( 'x-acme-signature' );
}
```

## Right

```php
<?php
function acme_webhook_permission( WP_REST_Request $request ) {
	$secret = defined( 'ACME_WEBHOOK_SECRET' ) ? (string) ACME_WEBHOOK_SECRET : '';
	if ( '' === $secret ) {
		return false;
	}
	$expected = hash_hmac( 'sha256', $request->get_body(), $secret );
	return hash_equals( $expected, (string) $request->get_header( 'x-acme-signature' ) );
}
```

## Test

Send the same event with a changed byte in the body and the old signature: the route must answer 401 or 403. Send it with the correct signature, computed over the exact body that you send, and expect the normal answer. Then set the secret to an empty string and confirm every request is refused.

## Applies to

Routes and `admin-post.php` or `admin-ajax.php` handlers that receive calls from a payment, mail or Git provider. The header name, the hash and the encoding of the signature (hex or Base64) are set by the provider, so follow its documentation. If it signs a timestamp too, reject old ones so that a copied request cannot be replayed.
