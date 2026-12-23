---
slug: client-side-media-server-hooks-and-csp
title: "Client-side media processing: which image hooks still fire, finalize pass, CSP and remote imports"
type: change
status: released
topic: plugin-basics
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/07/22/client-side-media-processing-in-wordpress-7-1/"
summary: "When the browser makes the sub-sizes, wp_generate_attachment_metadata runs twice (create, then update on finalize), server image editor hooks stay silent, a CSP needs worker-src blob:, and remote images are imported by sending a url to the media endpoint."
fix: "Handle both metadata passes, allow blob: workers in the CSP, and send the URL to POST /wp/v2/media instead of fetching image bytes in JavaScript."
aliases: ["wp_generate_attachment_metadata create update", "wp_image_editors not firing", "image_make_intermediate_size not called", "image_memory_limit", "worker-src blob", "Document-Isolation-Policy", "wp_send_document_isolation_policy_header", "SharedArrayBuffer editor", "heic upload wordpress", "animated_video media_details", "image_quality sideload"]
updated: 2026-12-20
---

## Why

With client-side media processing (Chromium 137 or newer, WordPress 7.1) the browser resizes, converts and creates every sub-size with WebAssembly, then uploads each file. Code written for the server pipeline changes in a few places.

- `wp_generate_attachment_metadata` still runs, but twice: with context `create` on the first upload and `update` after `POST /wp/v2/media/{id}/finalize`. A callback that adds a watermark or syncs to a CDN must work on both passes and must not fail the second. A failing finalize is only logged; the upload stays.
- The hooks of the server image editor never fire: `wp_image_editors`, `image_memory_limit` and `image_make_intermediate_size`. These filters are still read and applied by the client: `big_image_size_threshold`, `image_editor_output_format`, `image_save_progressive`, `wp_image_maybe_exif_rotate`, `wp_editor_set_quality` and `jpeg_quality`. Quality is resolved per size and sent as `image_quality`.
- The supported types are fixed to JPEG, PNG, GIF, WebP and AVIF. HEIC is turned into JPEG before upload and the original is kept as a companion file. An opaque animated GIF gets a companion video in `media_details.animated_video`.
- The editor is cross-origin isolated by the `Document-Isolation-Policy` header; the 7.2 functions for it are in the entry on cross-origin isolation functions.
- A site with a Content Security Policy needs `worker-src 'self' blob:;`, or the worker cannot start and the upload falls back to the server.
- Fetching a remote image in the browser fails under isolation. Send `url` to `POST /wp/v2/media` and the server downloads and sideloads it.

The filter `wp_client_side_media_processing_enabled` turns the whole pipeline off.

## Right

```php
<?php
add_filter(
	'wp_generate_attachment_metadata',
	static function ( $metadata, $attachment_id, $context = 'create' ) {
		if ( 'update' !== $context ) {
			return $metadata; // Sub-sizes do not exist yet on the first pass.
		}
		acme_sync_sizes_to_cdn( $attachment_id, $metadata );
		return $metadata;
	},
	10,
	3
);
```

## Test

Upload a large image in the block editor in Chrome over HTTPS and log the context in the callback: `create`, then `update`. Return `false` from `wp_client_side_media_processing_enabled`: the server creates the sub-sizes and the filter runs as before.

## Applies to

Plugins that process uploads, set a CSP or import images, on WordPress 7.1 and later. Firefox and Safari use the server path.
