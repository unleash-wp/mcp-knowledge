---
slug: private-upload-readable-by-anyone
title: "Personal files saved in the uploads folder can be opened by anyone"
type: security
status: released
topic: untrusted-input
wordpress:
  min: "4.9"
source: "https://developer.wordpress.org/reference/functions/wp_privacy_generate_personal_data_export_file/"
summary: "wp_handle_upload() keeps the name of the file in a public folder, so a CV, invoice or ID can be opened by anyone who guesses the address. Store it under a random name and send it through a handler that checks the permission."
fix: "Give the file a random name with unique_filename_callback, store only its path, and send it through a handler that checks who may read it."
aliases: ["private file", "private upload", "protect uploads", "cv upload", "resume upload", "private documents", "invoice download", "personal data upload", "restrict file access", "download only for admins", "attachment access", "screenshot upload", "sensitive files", "file not public"]
signals:
  - match: '\bwp_handle_(?:upload|sideload)\s*\('
    class: context
    language: php
    stripStrings: true
    condition: "Does the file belong to one person, such as a CV, an invoice or a screenshot in a ticket? Then a plain link to it is a leak, also when the task asks for a link. A public image is fine."
    unless: '\bunique_filename_callback\b|\bwp_generate_(?:password|uuid4)\s*\(|\brandom_bytes\s*\('
    unlessIn: file
updated: 2026-12-20
---

## Why

The web server sends files from `wp-content/uploads` without asking WordPress, so no login and no capability is checked. `wp_handle_upload()` keeps the name the sender chose: `cv.pdf` in the folder of this month is easy to guess, and the next one is `cv-1.pdf`. A download handler with a capability check does not help while the file itself has a guessable address.

WordPress stores its own personal data exports under a name with 32 random characters in a folder with an empty `index.php`. The random name is what protects the file: keep the extension in it, never print the address, and send the file through a handler. If the server lists folders, the name is visible there: use an own folder with an `index.php` that prints nothing. The example relies on the random name only. An `.htaccess` file alone is not enough, nginx ignores it. A folder outside the web root is safer still if the host has one.

## Wrong

```php
<?php
$file = wp_handle_upload( $_FILES['cv'], array( 'test_form' => false, 'mimes' => array( 'pdf' => 'application/pdf' ) ) );
acme_save_entry( $file['url'] );
```

## Right

```php
<?php
function acme_store_private_file( $upload ) {
	require_once ABSPATH . 'wp-admin/includes/file.php';
	$file = wp_handle_upload(
		$upload,
		array(
			'test_form'                => false,
			'mimes'                    => array( 'pdf' => 'application/pdf' ),
			'unique_filename_callback' => static function ( $dir, $name, $ext ) {
				return wp_generate_password( 32, false ) . $ext;
			},
		)
	);
	return isset( $file['error'] ) ? new WP_Error( 'acme_upload', $file['error'] ) : $file['file'];
}

add_action( 'admin_post_acme_file', 'acme_send_file' );
function acme_send_file() {
	$id = absint( $_GET['id'] ?? 0 );
	check_admin_referer( 'acme_file_' . $id );
	$path = current_user_can( 'manage_options' ) ? acme_get_file_path( $id ) : '';
	if ( ! $path || ! is_readable( $path ) ) {
		wp_die( esc_html__( 'You cannot open this file.', 'acme' ), '', array( 'response' => 403 ) );
	}
	nocache_headers();
	header( 'Content-Type: application/pdf' );
	header( 'X-Content-Type-Options: nosniff' );
	header( 'Content-Disposition: attachment; filename="file-' . $id . '.pdf"' );
	readfile( $path ); // phpcs:ignore WordPress.WP.AlternativeFunctions.file_system_operations_readfile -- Sends the file to the browser, WP_Filesystem cannot do that.
	exit;
}
```

## Test

Upload a file named `cv.pdf`. The stored name must not contain `cv`, and the page must not contain the address of the file. Open the download link logged out and as a subscriber: no file comes back. As an administrator the file opens.

## Applies to

Applications, invoices, contracts, screenshots and files in support tickets. When users may open their own file, compare its owner with `get_current_user_id()` instead of asking for `manage_options`. `acme_get_file_path()` stands for your own lookup by ID. Files that everyone may see, such as images in posts, stay in the Media Library. Also check `$upload['size']` against a limit before you call `wp_handle_upload()`.
