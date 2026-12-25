---
slug: js-redirect-to-address-from-url
title: "Browser sent to an address taken from the URL"
type: security
topic: untrusted-input
status: released
wordpress: {}
source: "https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/11-Client-side_Testing/04-Testing_for_Client-side_URL_Redirect"
summary: "A script that sets location from a URL parameter lets a link send visitors to any website, and a javascript: address runs as script on your page."
fix: "Parse the value with new URL() against your own origin and go there only when the origin is still yours."
aliases: ["open redirect JavaScript", "location.href from parameter", "redirect_to in JavaScript", "window.location XSS", "javascript: URL", "location.assign"]
updated: 2026-12-24
---

## Why

Anyone can write a link to your site with a parameter such as `?next=` with the address of another website. A script that assigns it to `location` moves the visitor away after they trusted your domain, which makes phishing easy. A value such as `javascript:alert(1)` is worse, because the browser runs it on your page with the visitor's session. A test that the text starts with `/` is not enough on its own, since an address that begins with two slashes also does and leads to another website.

## Wrong

```js
const next = new URLSearchParams( window.location.search ).get( 'next' );
if ( next ) {
	window.location.href = next;
}
```

## Right

```js
const next = new URLSearchParams( window.location.search ).get( 'next' );
const target = new URL( next || '/', window.location.origin );
if ( target.origin === window.location.origin ) {
	window.location.href = target.href;
}
```

## Test

Open the page with `next` set to an address on another host, to one that begins with two slashes and to `javascript:alert(1)`. The browser must stay on your site and run nothing.

## Applies to

Front-end and admin scripts that set `location`, `location.href`, or call `location.assign()`, `location.replace()` or `window.open()` with a value read from the address. A fixed path with an encoded parameter after it stays on your site.
