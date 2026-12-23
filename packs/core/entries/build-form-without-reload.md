---
slug: build-form-without-reload
title: "How to send a form without reloading the page"
type: guide
status: released
wordpress:
  min: "5.0"
source: "https://developer.wordpress.org/block-editor/reference-guides/packages/packages-api-fetch/"
summary: "Send the form with wp.apiFetch to a REST route: core adds the REST nonce for logged-in users and the route checks permission and input. Use admin-ajax.php only to extend old code."
fix: "Add wp-api-fetch as a script dependency, post with wp.apiFetch to your own REST route and show the error message with textContent."
aliases: ["without page reload", "ajax form", "submit form with javascript", "fetch", "no page refresh", "async form", "submit via ajax", "wp.apiFetch", "admin-ajax", "inline form submit"]
signals:
  - match: '(?:^|[;{}>)])[ \t]*add_action\s*\(\s*[''"]wp_ajax_'
    flags: 'm'
    class: suggestion
    language: php
  - match: 'admin_url\s*\(\s*[''"]admin-ajax\.php'
    class: suggestion
    language: php
  - match: '\bajaxurl\b|admin-ajax\.php'
    class: suggestion
    language: js
updated: 2026-12-20
---

## Why

Use the REST API for new code. For logged-in users add `wp-api-fetch` as a dependency when you enqueue the script: core sets up the root URL and the `X-WP-Nonce` header, so you write no nonce code. Do not use it for visitors. Core puts the nonce into the script for everyone, and `rest_cookie_check_errors()` rejects an expired one with 403 `rest_cookie_invalid_nonce`, which a cached page produces. A visitor form uses plain `fetch()` without the header: with no nonce the request counts as logged out, which is what it is. The server side is a route, see the guide on custom REST routes: a logged-in form needs a capability check, a visitor form a public route with validation, a rate limit and a spam check. `admin-ajax.php` still works and is right when you extend code that already uses it, but you then need `check_ajax_referer()`, `current_user_can()` and `wp_send_json_success()` yourself. Show the result or the error next to the form, with `textContent`, never `innerHTML`.

## Right

```js
// Logged-in users: wp.apiFetch adds the nonce.
const form = document.querySelector( '#acme-form' );
form.addEventListener( 'submit', async ( event ) => {
	event.preventDefault();
	try {
		await wp.apiFetch( { path: '/acme/v1/messages', method: 'POST', data: { text: form.elements.text.value } } );
		form.reset();
	} catch ( error ) {
		form.querySelector( '.acme-error' ).textContent = error.message;
	}
} );

// Visitors: plain fetch, no nonce header, route with __return_true.
const contact = document.querySelector( '#acme-contact' );
contact.addEventListener( 'submit', async ( event ) => {
	event.preventDefault();
	const status = contact.querySelector( '.acme-status' );
	const button = contact.querySelector( '[type="submit"]' );
	button.disabled = true;
	try {
		const response = await fetch( contact.action, {
			method: 'POST',
			headers: { 'Content-Type': 'application/json' },
			body: JSON.stringify( { text: contact.elements.text.value, website: contact.elements.website.value } ),
		} );
		const result = await response.json();
		status.textContent = response.ok ? contact.dataset.thanks : result.message ?? contact.dataset.failed;
		if ( response.ok ) {
			contact.reset();
		}
	} catch ( error ) {
		status.textContent = contact.dataset.failed;
	} finally {
		button.disabled = false;
	}
} );
```

## Test

Submit the logged-in form: the request carries `X-WP-Nonce` and the route answers 201. Submit the visitor form from a page that was cached a day ago, logged out: no nonce header, answer 201, thank-you text, empty form, no page load. Switch the network off: the failure text appears and the button works again. Send a value over the length limit: 400 with a message.

## Applies to

Front end and admin forms that call your own REST route. The logged-in script must depend on `wp-api-fetch` or `wp.apiFetch` is undefined. The visitor form needs the route URL, for example `action="<?php echo esc_url( rest_url( 'acme/v1/contact' ) ); ?>"` on the form. The texts come translated from PHP in `data-thanks` and `data-failed`.
