---
slug: archive-extract-entry-names
title: "Extracting a zip from a user with ZipArchive::extractTo or unzip_file without checking the entry names"
type: security
status: released
topic: untrusted-input
wordpress:
  min: "5.9"
source: "https://developer.wordpress.org/reference/functions/unzip_file/"
summary: "unzip_file() skips entries whose names fail validate_file() but does not look at file types, count or size, so a zip from a visitor can put .php files into a served folder; ZipArchive::extractTo() gives no such guarantee at all."
fix: "Scan the entries first (names, allowed types, number, total size), then extract into a new folder, and keep the folder out of reach of the web server where you can."
aliases: ["zip slip", "ZipArchive extractTo", "unzip_file", "validate_file", "zip upload plugin", "import zip", "theme zip upload", "php file in uploads", "zip bomb", "archive traversal", "CWE-22", "CWE-409", "PclZip"]
updated: 2026-12-20
---

## Why

Each entry in a zip has a name chosen by whoever made the file. It may contain `../`, begin with a slash or hide `.php`. Files can land outside the target folder, or code in a folder the web server runs. A small zip that unpacks to many gigabytes is a third danger.

What core does: `unzip_file()` (`wp-admin/includes/file.php`) opens the archive with `ZipArchive::CHECKCONS`, skips `__MACOSX/` and every entry for which `validate_file()` is not 0, creates the folders and writes each file with `$wp_filesystem->put_contents( $to . $name, ... )`. Because it writes the file contents itself, an entry that was a symlink in the archive becomes a plain file. `validate_file()` rejects names with `../` in the middle or more than one `../`, a drive letter in the second position and a `//` start. It does not reject a leading single slash (the join with `$to` keeps it inside), and neither function checks the extension, the number of entries or the unpacked size.

`ZipArchive::extractTo()` is not a reliable guard. On PHP 8.4 a test zip with the names `../up.txt` and `/abs.txt` was unpacked inside the target folder, but that depends on the PHP and libzip version, so a check of your own is still needed. See also `security-release-7-1-2-template-path-and-zip-entries`.

## Wrong

```php
<?php
function acme_import_zip( $zip_file ) {
	$upload = wp_upload_dir();
	$zip    = new ZipArchive();
	if ( true === $zip->open( $zip_file ) ) {
		$zip->extractTo( $upload['basedir'] . '/acme-import' );
		$zip->close();
	}
}
```

## Right

```php
<?php
function acme_zip_entries_ok( $zip_file ) {
	$zip = new ZipArchive();
	if ( true !== $zip->open( $zip_file, ZipArchive::CHECKCONS ) || $zip->count() > 200 ) {
		return false;
	}
	$total = 0;
	$count = $zip->count();
	for ( $i = 0; $i < $count; $i++ ) {
		$info = $zip->statIndex( $i );
		$name = $info ? $info['name'] : '';
		if ( '' === $name || 0 !== validate_file( $name ) || str_starts_with( $name, '/' ) ) {
			$zip->close();
			return false;
		}
		if ( str_ends_with( $name, '/' ) ) {
			continue;
		}
		$type   = wp_check_filetype(
			$name,
			array(
				'jpg|jpeg|jpe' => 'image/jpeg',
				'png'          => 'image/png',
				'txt'          => 'text/plain',
			)
		);
		$total += $info['size'];
		$bad    = preg_match( '#(^|/)\.|\.(php\d?|phtml|phar|pht)(\.|/|$)#i', $name );
		if ( empty( $type['ext'] ) || $bad || $total > 20 * MB_IN_BYTES ) {
			$zip->close();
			return false;
		}
	}
	$zip->close();
	return true;
}

function acme_import_zip( $zip_file ) {
	if ( ! acme_zip_entries_ok( $zip_file ) ) {
		return new WP_Error( 'acme_zip_rejected', __( 'This zip file cannot be imported.', 'acme' ) );
	}
	require_once ABSPATH . 'wp-admin/includes/file.php';
	WP_Filesystem();
	$upload = wp_upload_dir();
	return unzip_file( $zip_file, trailingslashit( $upload['basedir'] ) . 'acme-' . wp_generate_password( 12, false ) );
}
```

## Test

Make a zip with `notes.txt` and one with `shell.php`. The first imports, the second returns `acme_zip_rejected`, and nothing lands in the upload folder. Also try `shell.php.jpg` and `.htaccess`: both are rejected. Add 300 small files to another zip and check the count limit. Make the zip names with a script on a test site.

## Applies to

Plugins that import a zip of content, templates, fonts or settings from an upload or a URL. A folder under the uploads path can be served, so the check refuses every name with a php-like segment (`.php`, `.phtml`, `.phar`, also in the middle as in `shell.php.jpg`, because `wp_check_filetype()` only reads the last extension) and every name that starts with a dot such as `.htaccess`. Pass your own list of allowed types: without it, a user with `unfiltered_html` also gets html and js. The size in `statIndex()` is the size the zip itself claims; the sum is only a first gate and does not stop a forged size (zip bomb), so limit the bytes while extracting as well.
