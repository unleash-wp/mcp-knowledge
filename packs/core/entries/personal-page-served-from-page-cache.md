---
slug: personal-page-served-from-page-cache
title: "A page or REST answer with one person's data that a page cache, a shared transient or a CDN can serve to someone else"
type: security
status: released
topic: secrets
wordpress: {}
source: "https://developer.wordpress.org/reference/functions/nocache_headers/"
summary: "Output that depends on the visitor (account page, order status by link, user box) is stored once and served to the next visitor when it gets no no-cache headers, or when it is saved in a transient or object cache under a key without the user."
fix: "Call nocache_headers() and define DONOTCACHEPAGE on personal pages, send Cache-Control private, no-store on REST answers by key, and keep the user ID in every cache key."
aliases: ["DONOTCACHEPAGE", "nocache_headers", "cache-control private no-store", "page cache shows other user data", "account page cached", "shortcode user data cache", "transient per user", "CDN cache personal data", "wp_get_nocache_headers", "Vary Cookie", "CWE-524", "CWE-525"]
updated: 2026-12-20
---

## Why

A page cache or a CDN gives the answer for one request to the next request for the same address. Personal data in it reaches the next visitor, and so does a transient with one key for all users.

Core helps in part. `nocache_headers()` sends `Cache-Control: no-cache, must-revalidate, max-age=0, no-store, private` but not after output has started, so call it on `template_redirect`, not in a shortcode. The REST server sends these headers only for logged-in users (filter `rest_send_nocache_headers`), so a route that answers by a key in the URL is not covered. `DONOTCACHEPAGE` is not read by core: page-cache plugins check it, so test yours and send the headers too. Keep the user ID in every cache key.

## Wrong

```php
<?php
add_shortcode(
	'acme_account',
	static function () {
		$html = get_transient( 'acme_account_box' ); // One key for every user.
		if ( false === $html ) {
			$html = '<p>' . esc_html( wp_get_current_user()->user_email ) . '</p>';
			set_transient( 'acme_account_box', $html, HOUR_IN_SECONDS );
		}
		return $html;
	}
);
```

## Right

```php
<?php
add_action(
	'template_redirect',
	static function () {
		if ( is_singular() && has_shortcode( (string) get_post_field( 'post_content' ), 'acme_account' ) ) {
			if ( ! defined( 'DONOTCACHEPAGE' ) ) {
				define( 'DONOTCACHEPAGE', true );
			}
			nocache_headers();
		}
	}
);

add_shortcode(
	'acme_account',
	static function () {
		return is_user_logged_in() ? '<p>' . esc_html( wp_get_current_user()->user_email ) . '</p>' : '';
	}
);

function acme_order_status( WP_REST_Request $request ) {
	$response = rest_ensure_response( array( 'status' => acme_status_for_key( (string) $request['key'] ) ) );
	$response->header( 'Cache-Control', 'private, no-store' );
	return $response;
}
```

## Test

Log in as user A, open the account page, then open it as user B in another browser with the cache plugin active: B sees only B. Check the response headers of the page and of the route: `Cache-Control` has `no-store` and `private`. With the wrong code, B sees the address of A. Use two test users.

## Applies to

Account, order, download and form pages, REST routes that answer by token or key, and any fragment that uses `wp_get_current_user()`. A page that only differs for logged-in users usually bypasses the cache by the login cookie, but not every cache does; do not rely on it for secrets. Check for the shortcode, not one page slug, because editors place it on other pages; defining `DONOTCACHEPAGE` inside the shortcode catches the rest, but the headers need `template_redirect`. A CDN needs its own bypass rule: `Vary: Cookie` helps only where the cache honors it. A key in the REST URL ends up in server and CDN logs, so send it in a POST body or a header.
