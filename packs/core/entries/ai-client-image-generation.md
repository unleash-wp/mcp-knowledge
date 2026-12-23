---
slug: ai-client-image-generation
title: "Generating an image with the WordPress AI client and giving it enough time"
type: guide
status: released
wordpress:
  min: "7.0"
source: "https://developer.wordpress.org/reference/functions/wp_ai_client_prompt/"
summary: "generate_image() returns a File or a WP_Error after checking is_supported_for_image_generation(); the file can be inline base64 data or a remote URL, and the HTTP timeout is 30 seconds unless wp_ai_client_default_request_timeout says otherwise."
fix: "Check is_supported_for_image_generation(), call generate_image(), handle WP_Error, save the File with wp_upload_bits(), and raise the timeout with wp_ai_client_default_request_timeout."
aliases: ["generate_image", "ai image generation", "wp_ai_client_default_request_timeout", "is_supported_for_image_generation", "ai client timeout", "ai image to media library", "getBase64Data", "image from prompt"]
updated: 2026-12-20
---

## Why

Text generation usually answers in seconds, an image often does not. The AI client sends its HTTP request with a default timeout of 30 seconds, and a provider that needs longer ends in a `WP_Error`. The filter `wp_ai_client_default_request_timeout` changes the number for all builders; since 7.2 it gets the class name of the builder as a second argument, so a plugin can raise the limit for the prompt builder and leave embeddings alone. The filter must return a non-negative number, otherwise core reports `_doing_it_wrong` and keeps 30. The call itself follows the text guide: `is_supported_for_image_generation()` tells whether a configured provider can make images, and `generate_image()` returns a `File` or a `WP_Error`. The `File` is either inline, with base64 data from `getBase64Data()`, or remote, with an address from `getUrl()`; `isInline()` and `isRemote()` tell which. Core does not store it anywhere. To keep the image, decode the data and save it through the upload functions so that the extension check applies, and create the attachment from the result. An image generated for a visitor request costs the site's AI access, so keep the capability check from the text guide.

## Right

```php
<?php
function acme_make_image( $description ) {
	if ( ! current_user_can( 'upload_files' ) ) {
		return new WP_Error( 'acme_forbidden', __( 'You are not allowed to do this.', 'acme' ) );
	}
	if ( ! function_exists( 'wp_ai_client_prompt' ) || ! wp_supports_ai() ) {
		return new WP_Error( 'acme_no_ai', __( 'AI is not available on this site.', 'acme' ) );
	}
	$builder = wp_ai_client_prompt( mb_substr( (string) $description, 0, 1000 ) );
	if ( ! $builder->is_supported_for_image_generation() ) {
		return new WP_Error( 'acme_no_model', __( 'No AI provider is set up for images.', 'acme' ) );
	}
	$file = $builder->generate_image();
	if ( is_wp_error( $file ) ) {
		return $file;
	}
	if ( ! $file->isInline() ) {
		return new WP_Error( 'acme_remote_image', __( 'The provider returned an address, not an image.', 'acme' ) );
	}
	$extensions = array(
		'image/png'  => 'png',
		'image/jpeg' => 'jpg',
		'image/webp' => 'webp',
	);
	$mime       = $file->getMimeType();
	if ( ! isset( $extensions[ $mime ] ) ) {
		return new WP_Error( 'acme_image_type', __( 'The provider returned an image type we do not accept.', 'acme' ) );
	}
	// phpcs:ignore WordPress.PHP.DiscouragedPHPFunctions.obfuscation_base64_decode -- image bytes from the provider.
	$bytes = base64_decode( (string) $file->getBase64Data(), true );
	if ( false === $bytes ) {
		return new WP_Error( 'acme_bad_image', __( 'The image data is not valid.', 'acme' ) );
	}
	$upload = wp_upload_bits( 'acme-generated.' . $extensions[ $mime ], null, $bytes );
	if ( ! empty( $upload['error'] ) ) {
		return new WP_Error( 'acme_upload_failed', $upload['error'] );
	}
	return $upload;
}

add_filter(
	'wp_ai_client_default_request_timeout',
	static function ( $timeout ) {
		return max( (float) $timeout, 90.0 );
	}
);
```

## Test

Call the function as a subscriber (`acme_forbidden`), then with a provider that makes images and check that the returned array holds a `file` path that opens as an image. A full uploads folder gives `acme_upload_failed`. With a provider that returns a URL you get `acme_remote_image`; fetch it with `wp_safe_remote_get()` if your feature needs that case.

## Applies to

Plugins that make images from PHP on WordPress 7.0 and later. The file type of the result depends on the provider, so the example reads `getMimeType()` first and only then picks the extension. The two-argument form of the timeout filter needs 7.2; a callback that takes one argument works everywhere.
