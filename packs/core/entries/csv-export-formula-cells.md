---
slug: csv-export-formula-cells
title: "CSV export of user text: cells that start with = + - @ run as spreadsheet formulas"
type: security
status: released
topic: untrusted-input
wordpress: {}
source: "https://owasp.org/www-community/attacks/CSV_Injection"
summary: "fputcsv() writes a value as it is, so a form entry or user name that starts with =, +, - or @ becomes a formula when the file is opened in a spreadsheet program."
fix: "Check capability and nonce on the export, and put a single quote in front of every text cell that starts with =, +, -, @, a tab or a carriage return."
aliases: ["csv injection", "formula injection", "fputcsv", "export entries to csv", "export users csv", "spreadsheet formula", "excel export plugin", "download csv form submissions"]
updated: 2026-12-20
---

## Why

A CSV file has no types. Excel, LibreOffice and Google Sheets read a cell that starts with `=`, `+`, `-` or `@` as a formula, and also one that starts with a tab, a carriage return or a line feed. Some programs also accept the full-width forms ＝ ＋ － ＠, so check the first character with `mb_substr()` if you want to cover them. Data that visitors typed into a contact form, a profile or a comment lands in such cells when a plugin exports it, and the administrator who opens the file runs what the visitor wrote. `fputcsv()` adds quotes only so that the field parses; it does not look at the first character. The fix is on the export side: a text cell that starts with one of these characters gets a single quote in front, which makes the program show it as text. Excel may drop the quote after the file is saved and opened again, and some programs show it. Do this only for text fields, not for numbers you wrote yourself. The export is also a read of many records at once, so it needs a nonce and a capability check like any other admin action.

## Wrong

```php
<?php
add_action( 'admin_post_acme_export', 'acme_export_entries' );

function acme_export_entries() {
	header( 'Content-Type: text/csv; charset=utf-8' );
	header( 'Content-Disposition: attachment; filename="entries.csv"' );
	$out = fopen( 'php://output', 'w' );
	foreach ( acme_get_entries() as $row ) {
		fputcsv( $out, array( $row['name'], $row['email'], $row['message'] ), ',', '"', '\\' );
	}
	fclose( $out );
	exit;
}
```

## Right

```php
<?php
function acme_csv_cell( $value ) {
	$value = (string) $value;
	if ( '' !== $value && false !== strpos( "=+-@\t\r\n", $value[0] ) ) {
		return "'" . $value;
	}
	return $value;
}

add_action( 'admin_post_acme_export', 'acme_export_entries' );

function acme_export_entries() {
	check_admin_referer( 'acme_export' );
	if ( ! current_user_can( 'manage_options' ) ) {
		wp_die( esc_html__( 'You are not allowed to export entries.', 'acme' ), '', array( 'response' => 403 ) );
	}
	header( 'Content-Type: text/csv; charset=utf-8' );
	header( 'Content-Disposition: attachment; filename="entries.csv"' );
	$out = fopen( 'php://output', 'w' );
	foreach ( acme_get_entries() as $row ) {
		$cells = array_map( 'acme_csv_cell', array( $row['name'], $row['email'], $row['message'] ) );
		fputcsv( $out, $cells, ',', '"', '\\' );
	}
	fclose( $out );
	exit;
}
```

## Test

Store an entry with the name `=1+1` and export. In the wrong version the cell shows 2 in a spreadsheet; in the right version it shows `=1+1`. Call the export without a nonce and as a subscriber: both must stop.

## Applies to

Every export of text that people other than the reader typed: form entries, users, comments, orders. The same holds for CSV downloads built with `WP_List_Table` or WP-CLI commands that print CSV.
