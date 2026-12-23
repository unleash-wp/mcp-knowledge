---
slug: cookie-set-without-security-flags
title: "Plugin cookie set with setcookie() and no secure, HttpOnly or SameSite flag"
type: security
status: released
topic: secrets
wordpress: {}
source: "https://www.php.net/manual/en/function.setcookie.php"
summary: "A cookie that holds a session token or an id and is set with only name, value, time and path can be read by any script on the page and is sent over plain HTTP."
fix: "Use the array form of setcookie() with secure from is_ssl(), httponly true, a samesite value, and COOKIEPATH and COOKIE_DOMAIN."
aliases: ["setcookie", "cookie httponly", "cookie secure flag", "samesite cookie", "session cookie plugin", "COOKIEPATH", "COOKIE_DOMAIN", "cart cookie", "token in cookie"]
updated: 2026-12-20
---

## Why

Without the `httponly` flag a script on the page can read the cookie through `document.cookie`, so one XSS hole in any plugin steals the token. Without `secure` the browser also sends it over an unencrypted request. Without `samesite` it travels with requests started from other sites in browsers that do not default to Lax. Core sets its login cookies with the secure flag decided by the request and `httponly` true, in `wp_set_auth_cookie()`, and uses `COOKIEPATH` and `COOKIE_DOMAIN` so the cookie fits sites in a subfolder. A plugin that stores a cart id, a session token or a preference should do the same. The array form of `setcookie()` takes these flags since PHP 7.3, and WordPress needs PHP 7.4 or later. Set the cookie before any output. If your own JavaScript must read the value, do not put a secret in it. A token value comes from `wp_generate_password()`, never from user input.

## Wrong

```php
<?php
add_action(
	'init',
	function () {
		if ( ! isset( $_COOKIE['acme_session'] ) ) {
			setcookie( 'acme_session', wp_generate_password( 32, false ), time() + DAY_IN_SECONDS, '/' );
		}
	}
);
```

## Right

```php
<?php
add_action(
	'init',
	function () {
		if ( isset( $_COOKIE['acme_session'] ) || headers_sent() ) {
			return;
		}
		setcookie(
			'acme_session',
			wp_generate_password( 32, false ),
			array(
				'expires'  => time() + DAY_IN_SECONDS,
				'path'     => COOKIEPATH,
				'domain'   => COOKIE_DOMAIN,
				'secure'   => is_ssl(),
				'httponly' => true,
				'samesite' => 'Lax',
			)
		);
	}
);
```

## Test

Load the site over HTTPS and look at the cookie in the browser tools: Secure and HttpOnly are set and SameSite is Lax. Run `document.cookie` in the console: the value is not in the list.

## Applies to

Cookies set by plugins and themes that carry a token, an id or a choice that must not be changed by a script. A cookie that only stores a harmless display choice and is read by JavaScript can stay without HttpOnly.
