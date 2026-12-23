---
slug: media-cross-origin-isolation-functions-72
title: "wp_start_cross_origin_isolation_output_buffer and wp_add_crossorigin_attributes are deprecated"
type: change
status: released
topic: plugin-basics
wordpress:
  min: "7.2"
source: "https://make.wordpress.org/core/2026/11/17/media-changes-in-wordpress-7-2/"
summary: "WordPress 7.2 stops rewriting crossorigin attributes on the editor page; wp_send_document_isolation_policy_header() replaces the output buffer function, wp_add_crossorigin_attributes() has no replacement, and the Media Library and media modal use client-side processing."
fix: "Call wp_send_document_isolation_policy_header() instead, drop your own crossorigin injection, and opt a plugin screen in by sending the header through core before wp_enqueue_media()."
aliases: ["wp_send_document_isolation_policy_header", "wp_start_cross_origin_isolation_output_buffer", "wp_add_crossorigin_attributes", "Document-Isolation-Policy", "isolate-and-credentialless", "wp_is_cross_origin_isolated_request", "wp_is_document_isolation_policy_supported", "crossorigin anonymous CDN media", "window.crossOriginIsolated"]
updated: 2026-12-20
---

## Why

In 7.1 the editor page was buffered and every cross-origin script, style, audio and video got `crossorigin="anonymous"`. That could end in a blank screen on Chromium 137+ and broke media on hosts without `Access-Control-Allow-Origin`, such as a CDN. With `Document-Isolation-Policy: isolate-and-credentialless` the attribute is not needed. In 7.2 `wp_start_cross_origin_isolation_output_buffer()` only sends the header and is deprecated, and `wp_add_crossorigin_attributes()` returns the HTML unchanged and is deprecated without replacement. `wp_send_document_isolation_policy_header()` sends the header and returns false if headers were already sent or the browser lacks support (Chromium 137 and later). `wp_set_up_cross_origin_isolation()` now returns that boolean and also runs on `load-upload.php` (grid mode) and `load-media-new.php`. Helpers: `wp_is_document_isolation_policy_supported()`, `wp_is_cross_origin_isolated_request()` (true only when core sent the header) and `wp_get_media_library_upload_settings()`. The media modal only uses client-side uploads on a screen where core sent the header; a header your plugin sends itself does not count. Plugin code that injects `crossorigin` for the editor can go. Check `window.crossOriginIsolated` in the console.

## Right

```php
<?php
add_action(
	'load-toplevel_page_acme',
	static function () {
		if ( function_exists( 'wp_send_document_isolation_policy_header' ) && wp_is_client_side_media_processing_enabled() ) {
			wp_send_document_isolation_policy_header();
		}
	}
);
```

## Test

On 7.2 in Chrome open the screen: `window.crossOriginIsolated` is true and the response has the `Document-Isolation-Policy` header. The editor page no longer has `crossorigin` added to CDN media, and a call to either deprecated function logs a deprecation notice.

## Applies to

Plugins that isolate screens, inject crossorigin attributes or call the 7.1 functions, on WordPress 7.2 and later. Isolating a screen blocks access to iframes that are not isolated, so test it first.
