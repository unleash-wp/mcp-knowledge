---
slug: rest-cookie-auth-needs-nonce
title: "Logged-in REST request from JavaScript without a nonce"
type: guide
status: released
wordpress:
  min: "4.7"
source: "https://developer.wordpress.org/rest-api/using-the-rest-api/authentication/"
summary: "Cookie authentication for REST needs the wp_rest nonce in the X-WP-Nonce header; without it the request is handled as logged out even when the login cookie is valid."
fix: "Depend on wp-api-fetch, which sends the nonce, or send X-WP-Nonce with wp_create_nonce( 'wp_rest' )."
aliases: ["X-WP-Nonce", "wp_rest", "REST 401", "rest_cookie_invalid_nonce", "cookie authentication", "apiFetch", "without page reload", "ajax", "fetch", "frontend request", "submit a form"]
updated: 2026-12-20
---

## Why

A request without a nonce makes `rest_cookie_check_errors()` call `wp_set_current_user( 0 )`, so the route sees a visitor and its `permission_callback` answers 401 or 403 although the user is logged in. A nonce that is present but wrong or expired ends in the 403 error `rest_cookie_invalid_nonce`. The nonce belongs to the action `wp_rest`, and it can be sent in the `X-WP-Nonce` header or as the `_wpnonce` parameter.

## Wrong

```js
fetch( '/wp-json/acme/v1/settings', {
	method: 'POST',
	credentials: 'same-origin',
	headers: { 'Content-Type': 'application/json' },
	body: JSON.stringify( { color: 'blue' } ),
} );
```

## Right

```js
import apiFetch from '@wordpress/api-fetch';

apiFetch( {
	path: '/acme/v1/settings',
	method: 'POST',
	data: { color: 'blue' },
} );
```

## Test

Log in, open the admin page that runs the script, and trigger the call. The route must answer 200 for a user with the needed capability. Remove the capability and expect 403, not 401.

## Applies to

Scripts that call REST routes from wp-admin or from the front end of the same site. The script must list `wp-api-fetch` as a dependency so WordPress adds the nonce middleware. External clients use application passwords instead.
