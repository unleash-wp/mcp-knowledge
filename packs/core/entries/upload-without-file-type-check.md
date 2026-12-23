---
slug: upload-without-file-type-check
title: "File upload saved without checking its type"
type: security
status: released
wordpress:
  min: "2.8"
source: "https://developer.wordpress.org/reference/functions/wp_handle_upload/"
summary: "move_uploaded_file() with the name sent by the browser stores whatever arrives, including a PHP file in a web-accessible folder. wp_handle_upload() checks name and type against an allowed list."
fix: "Check nonce and capability, then pass the file to wp_handle_upload() with a mimes list that names only the types you accept."
aliases: ["move_uploaded_file", "unrestricted file upload", "file upload", "$_FILES", "wp_handle_upload", "upload without validation", "CWE-434", "upload a file", "users upload"]
signals:
  - match: '\bmove_uploaded_file\s*\('
    class: context
    language: php
    stripStrings: true
    condition: "Is the target file name taken from the upload, or the type not checked against a fixed list?"
updated: 2026-12-20
---

## Why

The name and type in `$_FILES` are written by the sender. Saving a file under that name in a folder that the web server serves lets someone upload `something.php` and then request it, which runs code on the server. This is one of the most serious flaws a plugin can have, because it needs no further step. `wp_handle_upload()` makes the name unique, compares extension and detected type against the allowed list, and refuses the rest with `Sorry, you are not allowed to upload this file type.` It also runs the name through `sanitize_file_name()`, which turns an inner extension that is not allowed into `.php_`, so `shell.php.png` does not stay executable by name. A name without an allowed extension, such as `.htaccess`, gets no type and is refused. For images, `wp_check_filetype_and_ext()` compares the extension with the real image type, for other files with `finfo` when the fileinfo extension is loaded. Three things switch this off or weaken it: a user with the `unfiltered_upload` capability is not refused, `'test_type' => false` skips the check and the type stays empty, so any name and content is stored (the browser type is taken only when the check ran, found no type and the user has `unfiltered_upload`), and a `mimes` list can only narrow, because `wp_check_filetype_and_ext()` still requires the type to be in `get_allowed_mime_types()`, and it should never name `php`, `html` or `svg`. Whether a stored `.php` file would run is a server setting that plugin code cannot see, so the allowed list is the protection you control.

## Wrong

```php
<?php
add_action( 'admin_post_acme_import', 'acme_import' );

function acme_import() {
	$target = WP_CONTENT_DIR . '/uploads/acme/' . $_FILES['import']['name'];
	move_uploaded_file( $_FILES['import']['tmp_name'], $target );
}
```

## Right

```php
<?php
add_action( 'admin_post_acme_import', 'acme_import' );

function acme_import() {
	check_admin_referer( 'acme_import' );
	if ( ! current_user_can( 'upload_files' ) || empty( $_FILES['import'] ) ) {
		wp_die( esc_html__( 'You are not allowed to do this.', 'acme' ), '', array( 'response' => 403 ) );
	}
	require_once ABSPATH . 'wp-admin/includes/file.php';
	$result = wp_handle_upload(
		$_FILES['import'],
		array(
			'test_form' => false,
			'mimes'     => array(
				'jpg|jpeg' => 'image/jpeg',
				'png'      => 'image/png',
			),
		)
	);
	if ( isset( $result['error'] ) ) {
		wp_die( esc_html( $result['error'] ) );
	}
	wp_safe_redirect( add_query_arg( 'uploaded', 1, admin_url( 'admin.php?page=acme' ) ) );
	exit;
}
```

## Test

Log in as a user without `unfiltered_upload`. That is every user unless `ALLOW_UNFILTERED_UPLOADS` is defined. Upload a file named `test.php` and one with a `.png` name but text content. Both must be refused with the message above, and the uploads folder must hold neither. Also upload `test.php.png` and expect either a refusal or a stored name that ends in `.php_.png`. Then upload a real PNG: the request must redirect to the page with `uploaded=1` and the file must exist under a safe name.

## Applies to

Every handler that reads `$_FILES`: admin pages, AJAX actions, REST routes. In REST use `$request->get_file_params()`. The list of types is a decision for each feature, so do not widen it to everything WordPress allows when the feature needs one format.
