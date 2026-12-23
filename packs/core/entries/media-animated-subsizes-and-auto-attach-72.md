---
slug: media-animated-subsizes-and-auto-attach-72
title: "Animated GIF and WebP sub-sizes, and images auto-attached to posts in the block editor"
type: change
status: released
topic: plugin-basics
wordpress:
  min: "7.2"
source: "https://make.wordpress.org/core/2026/11/17/media-changes-in-wordpress-7-2/"
summary: "With client-side media processing every sub-size of an animated GIF or WebP keeps its animation unless wp_generate_animated_image_subsizes returns false, and saving a post in the block editor attaches unattached Image blocks unless autoAttachMediaEnabled is false."
fix: "Return false from wp_generate_animated_image_subsizes for static first frames, set autoAttachMediaEnabled in block_editor_settings_all, and expect upload space checks for each sub-size on multisite."
aliases: ["wp_generate_animated_image_subsizes", "generate_animated_image_subsizes", "animated gif thumbnail", "autoAttachMediaEnabled", "auto attach media post", "unattached images", "post_parent attachment editor", "rest_upload_limited_space", "upload_filetypes sideload webp avif"]
updated: 2026-12-20
---

## Why

Resized animated GIFs always lost their animation on the server. In 7.2 the browser resizes every frame, so each sub-size of an animated GIF or WebP, cropped ones too, stays animated; a file that is too big to decode falls back to a still first frame. Server-side uploads still give static sub-sizes. Themes that assumed still thumbnails now get larger animated files; `wp_calculate_image_srcset()` still refuses to mix a full animated GIF with its sub-sizes. The filter `wp_generate_animated_image_subsizes` (boolean, default true) switches this off; its value appears on the REST index for users who can upload files. On multisite with the upload space check on, each sideloaded sub-size is now checked against the upload space and file size limit, so a site near its limit can end up with fewer sizes, or a failed upload with `rest_upload_limited_space`. A sideload also allows the attachment's own output format, such as WebP or AVIF, in `upload_filetypes`. Separately, when a post is saved by hand in the block editor, unattached Image blocks (up to 100, also in galleries) get this post as parent; images attached elsewhere, in templates or in synced patterns are skipped, and REST or WP-CLI saves are not affected. The feature is off when attachment pages are enabled, because a new parent changes the attachment URL.

## Right

```php
<?php
add_filter( 'wp_generate_animated_image_subsizes', '__return_false' );

add_filter(
	'block_editor_settings_all',
	static function ( array $settings ): array {
		$settings['autoAttachMediaEnabled'] = false;
		return $settings;
	}
);
```

## Test

On 7.2 in Chrome upload an animated GIF: the medium size is animated; with the filter it is a still image. Save a post with a new Image block and check `post_parent` of the attachment; with the setting false it stays 0.

## Applies to

Themes and plugins that handle GIF or WebP sizes, attachment parents or multisite uploads, on WordPress 7.2 and later.
