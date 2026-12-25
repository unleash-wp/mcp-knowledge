---
slug: admin-js-innerhtml-server-data
title: "innerHTML set from data that came from the server or the address"
type: security
status: released
wordpress:
  min: "4.6"
source: "https://owasp.org/www-community/attacks/DOM_Based_XSS"
summary: "Markup built in JavaScript from an AJAX or REST answer, a message or the address bar runs any script in the data. It does not matter that the server stored the value safely."
fix: "Set text with textContent or createElement, or pass the value through escapeHTML() from @wordpress/escape-html first."
aliases: ["innerHTML", "DOM XSS", "jQuery html()", "escapeHTML", "wp.escapeHtml", "textContent", "admin JavaScript XSS", "template string markup"]
updated: 2026-12-24
---

## Why

Escaping in PHP protects the page that PHP prints. When a script fetches data and builds a row, a list or a notice from it, that markup is created in the browser, and the PHP escaping is not involved. A title, a name or a custom field that holds `<img src=x onerror=...>` is then parsed as HTML and the handler runs in the admin's session. This is why such bugs sit in admin screens: the data comes from low-privilege users and is read by administrators. `textContent` and `createElement()` never parse markup. The `@wordpress/escape-html` package (`wp.escapeHtml` in the browser) has `escapeHTML()` for text and `escapeAttribute()` for attribute values. Values from the address bar are input too: `location.hash`, `location.search` and `document.referrer` are written by whoever builds the link. In jQuery 3.7.1, which WordPress ships, `$( location.hash )` is a selector because the string starts with `#`. Browsers encode `<`, `>`, quotes and spaces in the hash and query as `%XX`, so the risk starts where the script decodes: `$( decodeURIComponent( location.hash.slice( 1 ) ) )` can start with `<` and then builds elements. `.html()` and `.append()` with a string parse markup as well.

## Wrong

```js
function showRow( table, url ) {
	fetch( url )
		.then( ( response ) => response.json() )
		.then( ( item ) => {
			table.insertRow().innerHTML = '<td>' + item.name + '</td>';
		} );
}
```

## Right

```js
function showRow( table, url ) {
	fetch( url )
		.then( ( response ) => response.json() )
		.then( ( item ) => {
			table.insertRow().insertCell().textContent = item.name;
		} );
}
```

## Test

Return `<img src=x onerror=alert(1)>` as the name from the endpoint and open the screen. If the script reads the address, open the page with that text in `#` and in `?` and expect plain text or nothing, also when the script decodes the value. The wrong version fires the handler. The right version shows the text as it is.

## Applies to

Admin and front-end scripts that use `innerHTML`, `insertAdjacentHTML()`, jQuery `.html()` or a template string that becomes markup. A fragment that holds no data, or text that went through `escapeHTML()`, is fine. Server fields meant to be HTML, such as `content.rendered`, need `wp_kses_post()` rules on the server and still should not receive extra data.
