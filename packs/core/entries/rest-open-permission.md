---
slug: rest-open-permission
title: "REST route without a real permission check"
type: ai-mistake
status: released
wordpress:
  min: "5.5"
source: "https://developer.wordpress.org/rest-api/extending-the-rest-api/adding-custom-endpoints/"
summary: "A REST route that writes data or returns private data needs a permission_callback that checks a capability; a missing callback or __return_true leaves it open to everyone."
fix: "Return current_user_can() with the narrowest capability. A 401 for logged-in users: send the X-WP-Nonce header, do not open the callback."
aliases: ["secure route", "secure endpoint", "permission_callback missing", "__return_true", "REST API permission"]
signals:
  - match: '[''"]permission_callback[''"]\s*=>\s*(?:[''"]is_user_logged_in[''"]|__return_true\s*\(|(?:static\s+)?(?:function\s*\([^)]{0,80}\)\s*(?::\s*bool\s*)?\{\s*return|fn\s*\([^)]{0,80}\)\s*(?::\s*bool\s*)?=>)\s*true\b)'
    class: context
    language: php
    condition: "Does the route write data or return private data that needs more than a login or a fixed answer?"
  - match: '[''"]permission_callback[''"]\s*=>\s*[''"]__return_true[''"]'
    class: context
    language: php
    condition: "Does the route write data or return private data?"
  - match: '(?<!function )\bregister_rest_route\s*\([^;]{0,200}?,\s*\$\w+\s*(?:,\s*(?:true|false)\s*)?\)'
    class: context
    language: php
    condition: "Do the route arguments in the variable lack a permission_callback?"
    unless: '[''"]permission_callback[''"]\s*=>'
    unlessIn: function
  - match: '(?<!function )\bregister_rest_route\s*\((?![^;]{0,200}?,\s*\$\w+\s*(?:,\s*(?:true|false)\s*)?\))'
    class: context
    language: php
    condition: "Are the route arguments built without a permission_callback, also in the code that assembles them?"
    unless: '[''"]permission_callback[''"]\s*=>'
    unlessIn: call
  - match: '\bfunction\s+\w{0,40}(?:permission|allow|access|authori[sz]|can_)\w{0,40}\s*\([^)]{0,80}\)\s*(?::\s*bool\s*)?\{\s*return\s+true\s*;\s*\}'
    flags: 'i'
    class: context
    language: php
    stripStrings: true
    condition: "Is this the permission_callback of a route that writes or returns private data?"
updated: 2026-12-24
---

## Why

A REST route is a public URL. WordPress runs `permission_callback` before the route callback and answers with 401 or 403 when it returns false. Since WordPress 5.5 a route without the key logs a `_doing_it_wrong()` notice, but it still answers every request. `__return_true` does the same on purpose, which is right for public read-only data and wrong for anything that saves, deletes or exposes private data. Generated code often adds `__return_true` only to silence the notice. Requests that rely on the login cookie must send a `wp_rest` nonce in the `X-WP-Nonce` header, otherwise WordPress treats them as logged out and answers 401 even for administrators. The fix for that is the header, not an open callback.

## Wrong

```php
<?php
add_action( 'rest_api_init', function () {
	register_rest_route( 'acme/v1', '/settings', array(
		'methods'             => 'POST',
		'callback'            => 'acme_save_settings',
		'permission_callback' => '__return_true',
	) );
} );
```

## Right

```php
<?php
add_action( 'rest_api_init', function () {
	register_rest_route( 'acme/v1', '/settings', array(
		'methods'             => 'POST',
		'callback'            => 'acme_save_settings',
		'permission_callback' => function () {
			return current_user_can( 'manage_options' );
		},
	) );
} );
```

## Test

Request the route without logging in and expect 401 or 403. Request it again as a subscriber with a valid `X-WP-Nonce` header and expect 403. With debugging on, the missing-callback notice must not appear.

## Applies to

Every `register_rest_route()` call in plugins and themes, WordPress 5.5 and later. Routes that serve public read-only data may keep `__return_true`.
