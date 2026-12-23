---
slug: php-closing-tag-and-output-before-headers
title: "A closing PHP tag followed by whitespace sends output early and breaks headers and redirects"
type: ai-mistake
status: released
wordpress: {}
source: "https://www.php.net/manual/en/language.basic-syntax.phptags.php"
summary: "Text after ?> at the end of a file, a byte order mark, or an echo before header() or wp_redirect() makes PHP send output first, and the headers fail with 'headers already sent'."
fix: "Omit the closing tag in files that contain only PHP, save files as UTF-8 without a BOM, and send headers and redirects before any output."
aliases: ["headers already sent", "Cannot modify header information", "wp_redirect not working", "closing php tag", "whitespace before php tag", "BOM utf-8 php", "output started at"]
updated: 2026-12-20
---

## Why

PHP sends the HTTP headers with the first byte of output. A blank line after the final `?>` of an included file, a space before `<?php`, or a byte order mark is such output. After that, `header()`, `wp_redirect()`, `setcookie()` and `session_start()` fail with "Cannot modify header information - headers already sent by (output started at ...)", and a login or a redirect silently stops working. The PHP manual advises to leave out the closing tag at the end of a file that contains only PHP, which removes the risk. PHP removes a single newline directly after `?>`, so the problem appears when there is more than that. The warning names the file and line where the output began.

## Wrong

```php
<?php
// The file ends with the closing tag below and one extra blank line.
function acme_helper() {
	return 1;
}
?>

```

## Right

```php
<?php
function acme_helper() {
	return 1;
}
```

## Test

Request a page that redirects after the include, with `WP_DEBUG` on. The wrong file gives the warning with its path; the right one redirects. In PHP, serve a script with `php -S` and `output_buffering=0` to see the warning.

## Applies to

All PHP files in plugins and themes; mainly files that are included early, such as the main plugin file, `functions.php` and config files.
