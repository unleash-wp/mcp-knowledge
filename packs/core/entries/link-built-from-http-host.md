---
slug: link-built-from-http-host
title: "Link in a mail or page built from $_SERVER['HTTP_HOST'] instead of the site address"
type: security
status: released
topic: permissions
wordpress: {}
source: "https://developer.wordpress.org/reference/functions/home_url/"
summary: "The Host header comes from the request, so a link built from it in a reset or confirmation mail can point to another site while the key in it is valid."
fix: "Build links with home_url(), site_url() or network_site_url() and escape the parts that vary."
aliases: ["HTTP_HOST", "SERVER_NAME", "Host header injection", "password reset link host", "confirmation link in mail", "get_site_url", "network_site_url", "base url from request", "absolute url in plugin"]
updated: 2026-12-20
---

## Why

`$_SERVER['HTTP_HOST']` holds the `Host` header that the client sent. Some servers answer for any host name, and a proxy or a cached request can also carry a different one, so the value is not the address of your site. A mail with a one-time key and a link built from it can lead to another host, which then receives the key when the user clicks. Core builds its password reset link from the stored site address: `retrieve_password()` calls `network_site_url( 'wp-login.php?...&action=rp', 'login' )`. Do the same with `home_url()` for public pages and `site_url()` or `admin_url()` for the others, add the variable parts with `rawurlencode()` or `add_query_arg()` on already encoded values, and print the result through `esc_url()`. The scheme also comes from the setting and `is_ssl()`, not from the request. This only helps when `WP_HOME` and `WP_SITEURL` are fixed values or unset; a wp-config that builds them from `HTTP_HOST` brings the problem back.

## Wrong

```php
<?php
function acme_send_confirmation( $email, $key ) {
	$link = 'https://' . $_SERVER['HTTP_HOST'] . '/confirm/?key=' . $key;
	wp_mail( $email, __( 'Confirm your address', 'acme' ), $link );
}
```

## Right

```php
<?php
function acme_send_confirmation( $email, $key ) {
	$link = add_query_arg( 'key', rawurlencode( $key ), home_url( '/confirm/' ) );
	wp_mail(
		sanitize_email( $email ),
		__( 'Confirm your address', 'acme' ),
		sprintf(
			/* translators: %s: Confirmation link. */
			__( 'Open this link to confirm your address: %s', 'acme' ),
			esc_url_raw( $link )
		)
	);
}
```

## Test

Send the request that triggers the mail with a changed header, for example `curl -H 'Host: other.test' ...`, and read the mail in a catcher. The wrong version contains `other.test`, the right one the address from Settings, General.

## Applies to

Mails, redirects, canonical links and JSON responses that contain an absolute address. `$_SERVER['HTTP_HOST']` is fine for logging. For a multisite network use `network_site_url()` or the address of the site the link belongs to.
