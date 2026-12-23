---
slug: security-release-7-1-2-template-path-and-zip-entries
title: "A file name from a slug, a template or a zip entry that leaves its folder"
type: ai-mistake
status: released
wordpress: {}
source: "https://wordpress.org/news/2026/09/wordpress-7-1-2-release/"
summary: "Releases 6.9.2, 7.1.1 and 7.1.2 fixed paths that left their folder: a zip entry name, a template slug and template resolution. Join, resolve with realpath() and check that the result is inside the folder."
fix: "Reject names with validate_file(), then check that realpath() of the joined path starts with realpath() of the folder. A template_include filter must return a string."
aliases: ["realpath containment", "zip slip", "unzip path", "template slug path", "template_include string", "ZipArchive extractTo", "file name from slug", "layout slug include"]
updated: 2026-12-20
---

## Why

A name that a user or an archive supplies is joined to a base folder, and `..` or an absolute path in it moves the result out. The fixes touched three places that look unrelated: the names inside a zip file, a template slug used to find a file, and the step that finds the template to include. `validate_file()` rejects names with `..` and similar parts, but the safe check is on the final path: `realpath()` resolves links and dots, and the result must start with the real path of the folder, followed by a slash. Also keep the types right. After the 6.9.2 hardening some sites showed a blank page because a theme returned an object, not a string, from `template_include`; that filter takes a string path only.

## Wrong

```php
<?php
function acme_load_template( $slug ) {
	$file = get_stylesheet_directory() . '/layouts/' . $slug . '.php';
	if ( file_exists( $file ) ) {
		include $file;
	}
}
```

## Right

```php
<?php
function acme_load_template( $slug ) {
	$base = realpath( get_stylesheet_directory() . '/layouts' );
	$file = realpath( $base . '/' . $slug . '.php' );
	if ( false === $base || 0 !== validate_file( $slug ) || false === $file || ! str_starts_with( $file, $base . DIRECTORY_SEPARATOR ) ) {
		return;
	}
	include $file;
}
```

## Test

Create `secret.php` in the theme folder, next to the `layouts` folder, and add a file `layouts/home.php`. Call the function with `../secret` and with `home`. Also call it after renaming `layouts`: nothing may be included. The wrong version includes the first. The right version returns without output for the first and includes the second.

## Applies to

Code that builds a file path from a slug, a request value or the entry names of an archive. For zip files use the core function `unzip_file()`, which uses ZipArchive first and falls back to PclZip. Related entries: file paths built from request input, and the theme entry on template parts named in the request.
