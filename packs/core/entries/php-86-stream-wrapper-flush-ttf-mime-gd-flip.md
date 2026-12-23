---
slug: php-86-stream-wrapper-flush-ttf-mime-gd-flip
title: "PHP 8.6 with WordPress: stream_flush() in stream wrappers, font/ttf MIME type, GD flip"
type: change
status: released
wordpress:
  min: "7.2"
source: "https://make.wordpress.org/core/2026/11/23/wordpress-and-php-8-6/"
summary: "On PHP 8.6 fclose(), file_put_contents() and copy() fail for a stream wrapper without stream_flush(), TrueType files report font/ttf instead of font/sfnt, and imagecopyresampled() with negative sizes gives a black image."
fix: "Add stream_flush() returning true to your wrapper, accept both font/sfnt and font/ttf, use imageflip() to flip images, and replace spl_object_hash() with spl_object_id()."
aliases: ["stream_flush", "stream wrapper image_save_error", "font/sfnt", "font/ttf", "get_allowed_font_mime_types", "imageflip", "imagecopyresampled negative", "WP_Image_Editor_GD flip black image", "PHP 8.6 WordPress", "tests_add_filter spl_object_hash"]
updated: 2026-12-20
---

## Why

WordPress 7.2 is compatible with PHP 8.6 and keeps 7.4 as the minimum. Four things reach plugin code. First, PHP 8.6 treats a userspace stream wrapper with no `stream_flush()` method as failed when a stream is flushed or closed, so `fclose()`, `file_put_contents()` and `copy()` return false even if all bytes were written; saving an image to such a wrapper fails with `image_save_error`. The GD editor now checks the result, so a failed upload to remote storage is no longer reported as saved. Second, the bundled libmagic changed, so `.ttf` files report `font/ttf`; core accepts both types and `WP_Font_Utils::get_allowed_font_mime_types()` returns `font/ttf`, so a check for `font/sfnt` alone rejects valid fonts. Third, with GD 2.4 `imagecopyresampled()` with negative dimensions returns a black image; core flips with `imageflip()` now, and custom flip code must do the same. Fourth, `spl_object_hash()` is deprecated; `spl_object_id()` returns an int, so code that stores or compares the old 32-character string needs a look. Test suites that run PHP 8.6 need the 7.2 test library, which is not backported.

## Right

```php
<?php
class Acme_Stream_Wrapper {
	public function stream_flush() {
		// Nothing is buffered here, so the flush succeeds.
		return true;
	}
}

$is_ttf = in_array( $mime, array( 'font/sfnt', 'font/ttf' ), true );
imageflip( $image, IMG_FLIP_HORIZONTAL );
```

## Test

On PHP 8.6 write to a path of your wrapper with `file_put_contents()`: it returns the byte count with `stream_flush()` and false without it.

## Applies to

Plugins with stream wrappers, font or image handling, and test suites that run on PHP 8.6 and WordPress 7.2 or later.
