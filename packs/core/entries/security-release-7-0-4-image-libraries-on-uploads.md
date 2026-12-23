---
slug: security-release-7-0-4-image-libraries-on-uploads
title: "Opening uploaded files with Imagick without checking their type"
type: ai-mistake
status: released
wordpress: {}
source: "https://wordpress.org/news/2026/08/wordpress-7-0-4-release/"
summary: "Release 7.0.4 fixed remote code execution by an author through a crafted file on sites that use Imagick with Ghostscript. Imagick picks the format from the content and may start helper programs, so only open files you have checked as images, and prefer the core editor."
fix: "Check the type with wp_check_filetype_and_ext() against an allowed image list, open files through wp_get_image_editor(), and keep ImageMagick and Ghostscript updated."
aliases: ["imagick upload", "ghostscript", "imagemagick wordpress", "new Imagick", "wp_get_image_editor", "wp_image_editors", "pdf thumbnail upload", "image upload rce", "author upload remote code execution", "imagick format from content"]
updated: 2026-12-20
---

## Why

ImageMagick decides how to read a file from what is inside it, not from the extension, and for some formats, such as PDF, PostScript and EPS, it calls Ghostscript. A crafted file named like an image can therefore reach that program, and a flaw in it runs code on the server with the rights of the web user. Release 7.0.4 fixed this for uploads handled by core. A plugin that opens an uploaded file itself with `new Imagick( $path )` carries the same risk and no core fix helps it. Allow a short list of types and check them with `wp_check_filetype_and_ext()`, then open the file with `wp_get_image_editor()`, which uses the library that is set for the site. Hosts can restrict ImageMagick formats in its policy file, and the `wp_image_editors` filter can limit the editors that WordPress tries.

## Wrong

```php
<?php
function acme_make_thumb( $tmp_path ) {
	$image = new Imagick( $tmp_path );
	$image->thumbnailImage( 150, 150, true );
	$image->writeImage( $tmp_path . '.thumb.jpg' );
}
```

## Right

```php
<?php
function acme_make_thumb( $tmp_path, $name ) {
	$check = wp_check_filetype_and_ext( $tmp_path, $name, array( 'jpg|jpeg' => 'image/jpeg', 'png' => 'image/png', 'webp' => 'image/webp' ) );
	if ( empty( $check['type'] ) ) {
		return new WP_Error( 'acme_type', __( 'This file type is not allowed.', 'acme' ) );
	}
	$editor = wp_get_image_editor( $tmp_path );
	if ( is_wp_error( $editor ) ) {
		return $editor;
	}
	$editor->resize( 150, 150, true );
	return $editor->save( $tmp_path . '.thumb.jpg' );
}
```

## Test

Call the function with a PDF renamed to `a.jpg`. The wrong version hands it to Imagick. The right version returns the error and opens nothing.

## Applies to

Plugins that call Imagick, `convert` or Ghostscript on uploaded files. Core uploads are handled by the core fix. Also see the entry on uploads saved without a file type check.
