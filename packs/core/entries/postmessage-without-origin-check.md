---
slug: postmessage-without-origin-check
title: "window.postMessage handler that does not check event.origin, or sends with target '*'"
type: security
status: released
topic: permissions
wordpress: {}
source: "https://developer.wordpress.org/themes/customize-api/tools-for-improved-user-experience/"
summary: "A message listener runs for a message from any window that has a reference to the page, and a sender with target '*' hands the data to whatever page is in the frame at that moment."
fix: "Compare event.origin and event.source with the expected window, parse the data defensively, and give postMessage the exact target origin instead of '*'."
aliases: ["postMessage", "message event listener", "event.origin", "iframe messaging", "cross window message", "targetOrigin star", "wp.customize.Messenger", "preview iframe message", "embedded app iframe plugin"]
updated: 2026-12-20
---

## Why

Any page that can open or frame your page can send it a message, and the `message` event does not say who sent it unless you look. A handler that trusts the data lets a foreign page trigger what the handler does, for example saving settings or navigating. Sending with `'*'` does the opposite: the data goes to whatever document is in that window at that moment, even after a redirect. The Customizer shows the right shape. Its messenger in `customize/base.js` returns early when `event.origin` is not the expected origin, requires a JSON string with the expected fields and channel, and calls `postMessage( ..., this.origin() )` with the exact origin. Do the same in your own scripts for iframes, popups and embedded tools. Compare `event.source` as well, so that another frame of the same origin cannot speak for your frame. Treat the content as input: check the type, and make the server check rights again, since a message is not a login.

## Wrong

```js
window.addEventListener( 'message', ( event ) => {
	const data = JSON.parse( event.data );
	saveSettings( data.settings );
} );

frame.contentWindow.postMessage( JSON.stringify( payload ), '*' );
```

## Right

```js
const APP_ORIGIN = 'https://app.example.com';

window.addEventListener( 'message', ( event ) => {
	if ( event.origin !== APP_ORIGIN || event.source !== frame.contentWindow ) {
		return;
	}
	if ( typeof event.data !== 'string' ) {
		return;
	}
	let message;
	try {
		message = JSON.parse( event.data );
	} catch ( error ) {
		return;
	}
	if ( message && message.id === 'settings' && message.data !== null && typeof message.data === 'object' ) {
		// The REST route behind this call checks the nonce and the capability.
		saveSettings( message.data );
	}
} );

frame.contentWindow.postMessage( JSON.stringify( payload ), APP_ORIGIN );
```

## Test

From the browser console of another site, send a message to the page with `target.postMessage( '{"id":"settings","data":{}}', '*' )`: the handler must do nothing. Load a page of another origin into the frame and check that it does not receive the payload.

## Applies to

Plugin and theme scripts that talk to an iframe, a popup or a parent window, including preview and builder screens. Pass the origin from PHP with `wp_add_inline_script()` and `wp_json_encode()`; do not read it from the message.
