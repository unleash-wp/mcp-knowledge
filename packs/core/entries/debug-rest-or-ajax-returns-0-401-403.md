---
slug: debug-rest-or-ajax-returns-0-401-403
title: "REST or AJAX request answers 0, -1, 401, 403 or 404"
type: guide
status: released
wordpress:
  min: "4.7"
source: "https://developer.wordpress.org/rest-api/"
summary: "The answer code tells which check stopped the request, and each code maps to one place in the code."
fix: "Read the error code and HTTP status first, then fix the check that produced it: action registration, nonce, permission_callback or route registration."
aliases: ["admin-ajax returns 0", "ajax 400 bad request", "rest api 401 unauthorized", "rest api 403 forbidden", "rest_forbidden", "no route was found", "-1 response"]
updated: 2026-12-20
---

## Why

`admin-ajax.php` answers `0` with status 400 when there is no `action` or no callback on `wp_ajax_{action}` (logged in) or `wp_ajax_nopriv_{action}` (logged out). It answers `0` with status 200 when the callback returns without ending the request, so end with `wp_send_json_success()`, `wp_send_json_error()` or `wp_die()`. It answers `-1` with status 403 when `check_ajax_referer()` fails.

In REST, `rest_no_route` (404) means no route matches the path and method, often because registration did not run on `rest_api_init`. A `permission_callback` that returns false gives `rest_forbidden`, with status 403 for a logged-in user and 401 for a visitor. A 401 for a user who is logged in means the request arrived without the `wp_rest` nonce and was handled as logged out; `rest_cookie_invalid_nonce` (403) means the nonce was wrong or expired. See `rest-cookie-auth-needs-nonce`.

## Wrong

```js
apiFetch( { path: '/acme/v1/items' } ).catch( () => alert( 'Failed' ) );
```

## Right

```js
apiFetch( { path: '/acme/v1/items' } ).catch( ( error ) => {
	console.log( error.code, error.data && error.data.status );
} );
```

## Test

Repeat the request and compare `code` and `status` with the cases above. After the fix, the request must succeed as the intended user, and a visitor or a user without the capability must still get 401 or 403. With plain permalinks, test the route at `/?rest_route=/acme/v1/items`.

## Applies to

Requests from the block editor, wp-admin scripts and the front end. External clients with application passwords follow the same codes. Do not loosen `permission_callback` to make an error disappear.
