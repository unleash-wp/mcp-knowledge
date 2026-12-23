---
slug: build-custom-table
title: "How to create and query a custom database table"
type: guide
status: released
wordpress:
  min: "5.0"
source: "https://developer.wordpress.org/reference/functions/dbdelta/"
summary: "Create the table with dbDelta() on plugin activation, build the name from $wpdb->prefix, write with $wpdb->insert() and read with $wpdb->prepare()."
fix: "Run dbDelta() in an activation hook with get_charset_collate(); insert with format arrays; put every value into prepare() placeholders."
aliases: ["custom table", "create table", "database table", "own table", "dbdelta", "wpdb", "sql table", "store data in database", "custom database table", "$wpdb->insert", "slow query", "database queries"]
updated: 2026-12-20
---

## Why

Create the table once, on activation, with `dbDelta()`. It needs `upgrade.php`, one field per line, `PRIMARY KEY` followed by two spaces and the field in parentheses, and `KEY` instead of `INDEX`. Build the name from `$wpdb->prefix`, so multisite and custom prefixes work. Values never go into the SQL text: `$wpdb->insert()` takes a format array, and `$wpdb->prepare()` takes `%d` and `%s`. `insert()`, `update()` and `delete()` return `false` on error, and `update()` returns `0` when nothing changed, so test `false === $result` and report a failure instead of success. Store times in UTC with `gmdate()` and show them with `get_date_from_gmt()`; `mysql2date()` reads its input as site time. Page every list with `LIMIT` and `OFFSET`, so it is never cut at a fixed number without a way to the rest. Add an index for every column you filter or sort by. Keep a schema version in an option and run `dbDelta()` again when it changes, see plugin-schema-upgrade-on-version-change. On a network each site has its own prefix, and activation runs once with `$network_wide` set, so create the table of every other site on `wp_initialize_site` or on first use. Escape each field with `esc_html()` when you print it.

## Right

```php
<?php
register_activation_hook( __FILE__, 'acme_install' );
function acme_install() {
	global $wpdb;
	require_once ABSPATH . 'wp-admin/includes/upgrade.php';
	$table   = $wpdb->prefix . 'acme_log';
	$charset = $wpdb->get_charset_collate();
	dbDelta(
		"CREATE TABLE $table (
  id bigint(20) unsigned NOT NULL AUTO_INCREMENT,
  user_id bigint(20) unsigned NOT NULL,
  message text NOT NULL,
  created datetime NOT NULL,
  PRIMARY KEY  (id),
  KEY user_id (user_id)
) $charset;"
	);
}

function acme_log( $user_id, $message ) {
	global $wpdb;
	$row = array(
		'user_id' => $user_id,
		'message' => $message,
		'created' => gmdate( 'Y-m-d H:i:s' ),
	);
	// phpcs:ignore WordPress.DB.DirectDatabaseQuery -- Custom table, no core API.
	return false !== $wpdb->insert( $wpdb->prefix . 'acme_log', $row, array( '%d', '%s', '%s' ) );
}

function acme_get_log( $user_id, $page = 1 ) {
	global $wpdb;
	$offset = ( max( 1, (int) $page ) - 1 ) * 20;
	// phpcs:ignore WordPress.DB.DirectDatabaseQuery -- Custom table, no core API.
	return $wpdb->get_results( $wpdb->prepare( "SELECT id, message, created FROM {$wpdb->prefix}acme_log WHERE user_id = %d ORDER BY id DESC LIMIT 20 OFFSET %d", $user_id, $offset ) );
}
```

## Test

Activate the plugin and check with `wp db tables` that the table exists with the prefix. Call `acme_get_log()` with `"1 OR 1=1"` and check that only the cast number is used. Run the activation twice: no error and no second table. Insert 25 rows and check that page 2 holds the last 5. Make the insert fail, for example with a too long value in strict mode, and check that the caller sees `false`. Set the site time zone to UTC+2 and check that the shown time is two hours after the stored one.

## Applies to

Plugins that store many rows or data that does not fit posts, meta or options. Delete the table in `uninstall.php`, not on deactivation. If the table holds personal data, register an exporter and an eraser with the privacy hooks. Core objects (posts, users, terms) should stay in their own tables.
