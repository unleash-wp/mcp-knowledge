---
slug: theme-security-svg-upload-allowed
title: "SVG uploads allowed with a one line upload_mimes filter"
type: ai-mistake
status: released
wordpress: {}
source: "https://developer.wordpress.org/reference/hooks/upload_mimes/"
summary: "Adding svg to upload_mimes lets every user who may upload files store an image file that can hold script. Core does not clean SVG, so the file must be sanitized or the upload limited to trusted roles."
fix: "Do not add svg for all users. Allow it for a trusted capability only, sanitize the file on upload, or ship the SVG inside the theme as a file you reviewed."
aliases: ["svg upload", "upload_mimes svg", "allow svg wordpress", "image/svg+xml", "svg xss", "svg sanitize", "add svg to media library", "mime types filter", "svg theme"]
updated: 2026-12-20
---

## Why

WordPress leaves SVG out of the allowed upload types. An SVG file is XML that can contain `script` elements and event attributes, and a browser runs them when the file is opened on its own address. A snippet that adds `'svg' => 'image/svg+xml'` to `upload_mimes` for everybody therefore lets an author or any other role with the `upload_files` capability publish script on the site domain. On recent versions the file type check also compares the content with the extension, so a filter on `wp_check_filetype_and_ext` is often added as well, which widens the hole. If the theme needs SVG icons, put the reviewed files in the theme folder and print them from there. If users must upload SVG, limit that to a role you trust and run a sanitizer on the file during upload, then keep the filter off for everybody else.

## Wrong

```php
<?php
add_filter( 'upload_mimes', function ( $mimes ) {
	$mimes['svg'] = 'image/svg+xml';
	return $mimes;
} );
```

## Right

```php
<?php
add_filter( 'upload_mimes', function ( $mimes ) {
	if ( current_user_can( 'manage_options' ) ) {
		$mimes['svg'] = 'image/svg+xml';
	}
	return $mimes;
} );
// Also run an SVG sanitizer on the file in a wp_handle_upload_prefilter or wp_handle_upload callback.
```

## Test

Log in as an author and open the media upload. With the first filter an SVG is accepted. With the second it is refused for the author and accepted for an administrator.

## Applies to

Themes and plugins that call `upload_mimes` or `wp_check_filetype_and_ext` for svg. Icons that ship inside the theme folder do not go through the upload and need no filter.
