---
slug: security-decision-on-request-header
title: "Access or limit decided by a request header the sender controls"
type: security
status: released
wordpress:
  min: "2.0"
source: "https://www.php.net/manual/en/reserved.variables.server.php"
summary: "X-Forwarded-For, User-Agent and Referer are written by the client. Using them to allow a request, to count failed logins or to stand in for a nonce lets anyone choose the answer."
fix: "Use REMOTE_ADDR for the address, set up the proxy so that it is correct, and use a nonce and a capability check for permission."
aliases: ["HTTP_X_FORWARDED_FOR", "client IP", "HTTP_USER_AGENT", "HTTP_REFERER", "IP spoofing", "rate limit bypass", "referer check CSRF", "IP allowlist"]
signals:
  - match: '\$_SERVER\s*\[\s*[''"]HTTP_(?:X_FORWARDED_FOR|CLIENT_IP|X_REAL_IP)[''"]\s*\]'
    class: context
    language: php
    condition: "Is the address used to allow, block or count requests and not only to log or display it?"
updated: 2026-12-20
---

## Why

`REMOTE_ADDR` is the address of the machine that opened the connection. Every `HTTP_*` entry in `$_SERVER` is a header line that the client wrote, so a request can carry any `X-Forwarded-For`, `User-Agent` or `Referer`. A login limit that counts attempts per forwarded address is bypassed by changing the header with every try. An IP allowlist for an admin action is bypassed by sending an allowed address. A check that the Referer starts with the site's URL is not a replacement for a nonce, because the header can be set or left out. WordPress itself says so: `WP_Community_Events::get_unsafe_client_ip()` reads these headers and its comment warns that the result must not be used where the authenticity of the address matters.

Behind a reverse proxy `REMOTE_ADDR` shows the proxy. The right place to correct that is the web server, for example with its real IP module restricted to the proxy's addresses, so that PHP already sees the client address.

## Wrong

```php
<?php
function acme_is_allowed_ip() {
	$forwarded = isset( $_SERVER['HTTP_X_FORWARDED_FOR'] ) ? (string) $_SERVER['HTTP_X_FORWARDED_FOR'] : '';
	$ip        = trim( explode( ',', $forwarded )[0] );
	return in_array( $ip, array( '203.0.113.7' ), true );
}
```

## Right

```php
<?php
function acme_is_allowed_ip() {
	$ip = isset( $_SERVER['REMOTE_ADDR'] ) && is_string( $_SERVER['REMOTE_ADDR'] ) ? $_SERVER['REMOTE_ADDR'] : '';
	return false !== filter_var( $ip, FILTER_VALIDATE_IP ) && in_array( $ip, array( '203.0.113.7' ), true );
}
```

## Test

Send a request from an address that is not on the list and add the header `X-Forwarded-For: 203.0.113.7`. The wrong version accepts it. The right version refuses it. For a Referer used as a CSRF check, send the same request with the header removed and with a nonce missing: only a nonce check may decide.

## Applies to

Login limits, allowlists, block lists, IP-bound tokens and admin-post or AJAX actions. Reading the headers to log, to show a country or to pick a language is fine, as long as nothing is allowed because of them. If you must trust a forwarded header, accept it only when `REMOTE_ADDR` is a proxy you list, and read the entry that your own proxy added, which is the last one in the chain.
