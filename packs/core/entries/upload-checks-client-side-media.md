---
slug: upload-checks-client-side-media
title: "Upload checks that depend on upload-attachment or admin-ajax miss client-side media uploads"
type: change
status: released
wordpress:
  min: "7.1"
source: "https://developer.wordpress.org/reference/functions/wp_is_client_side_media_processing_enabled/"
summary: "When client-side media processing is on, the browser sends the image to POST /wp/v2/media and its sub-sizes to the sideload and finalize routes, so code that watches the upload-attachment AJAX action or DOING_AJAX sees nothing."
fix: "Check uploads on wp_handle_upload_prefilter and wp_handle_sideload_prefilter, or on add_attachment; the filter wp_client_side_media_processing_enabled switches the pipeline off."
aliases: ["upload-attachment action", "client side media processing", "media upload hook", "wp_handle_upload_prefilter", "sideload endpoint", "generate_sub_sizes", "DOING_AJAX upload", "cross origin isolation media", "wp_client_side_media_processing_enabled"]
updated: 2026-12-20
---

## Why

Plugins that scan, rename, limit or convert uploads often start from the request: they test for the AJAX action `upload-attachment`, for `DOING_AJAX`, or for `$_POST['action']` on the async upload script. WordPress 7.1 added client-side media processing: the browser resizes and converts the image with WebAssembly. It is on when the page is served over HTTPS or from localhost, and the filter `wp_client_side_media_processing_enabled` can switch it off. The server side has three parts: `POST /wp/v2/media` accepts `generate_sub_sizes` set to `false` and leaves the sub-sizes to the client, each sub-size arrives at `/wp/v2/media/{id}/sideload`, and `/wp/v2/media/{id}/finalize` closes the upload. These are REST requests, so the AJAX action never appears. The pipeline needs cross-origin isolation, which WordPress sets up with the `Document-Isolation-Policy` header for Chromium 137 or newer; WordPress 7.2 applies it to the Media Library grid and the "Add New Media File" screen as well. A check on the request therefore passes in one browser and is skipped in another. Hook into the file handling instead: the REST routes call `wp_handle_upload()` for the original and `wp_handle_sideload()` for sub-sizes, so `wp_handle_upload_prefilter` and `wp_handle_sideload_prefilter` run for both, as do `add_attachment` and `wp_generate_attachment_metadata` for the saved attachment. Those hooks also run for uploads through classic paths, so one check covers all of them.

## Wrong

```php
<?php
add_action(
	'admin_init',
	function () {
		if ( wp_doing_ajax() && isset( $_POST['action'] ) && 'upload-attachment' === $_POST['action'] ) {
			add_filter( 'wp_handle_upload_prefilter', 'acme_check_upload' );
		}
	}
);
```

## Right

```php
<?php
add_filter( 'wp_handle_upload_prefilter', 'acme_check_upload' );
add_filter( 'wp_handle_sideload_prefilter', 'acme_check_upload' );
```

## Test

In a Chromium browser on an HTTPS site, upload an image in the block editor and log inside `acme_check_upload`. The wrong version never logs; the right one logs the original and each sub-size.

## Applies to

Upload scanners, size limits and renaming plugins on WordPress 7.1 and later. Uploads by the REST API and by plugins that call `wp_handle_upload()` take the same hooks. Checking the file type itself is covered by the upload file-type entry.
