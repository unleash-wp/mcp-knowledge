---
slug: wpdb-no-backslash-escapes-removed
title: "wpdb removes NO_BACKSLASH_ESCAPES from the SQL mode in 7.2"
type: change
status: released
wordpress:
  min: "7.2"
source: "https://developer.wordpress.org/reference/classes/wpdb/set_sql_mode/"
summary: "On connect wpdb::set_sql_mode() drops modes WordPress cannot work with; since 7.2 the list includes NO_BACKSLASH_ESCAPES, so a session that relied on it gets normal backslash escaping."
fix: "Do not switch the mode on in your own queries; write SQL with $wpdb->prepare() and $wpdb->esc_like(), which assume backslash escapes."
aliases: ["NO_BACKSLASH_ESCAPES", "incompatible_sql_modes", "set_sql_mode", "sql_mode wordpress", "wpdb incompatible_modes", "backslash escape mysql", "SET SESSION sql_mode"]
updated: 2026-12-20
---

## Why

`wpdb` reads the SQL mode of the session when it connects and removes every mode on its list of incompatible modes: `NO_ZERO_DATE`, `ONLY_FULL_GROUP_BY`, `STRICT_TRANS_TABLES`, `STRICT_ALL_TABLES`, `TRADITIONAL`, `ANSI` and, since 7.2, `NO_BACKSLASH_ESCAPES`. The removal happens once, when the connection is made. A host that sets the mode globally therefore no longer changes how strings are read by WordPress queries. With the mode on, a backslash in a string literal is an ordinary character; without it, a backslash escapes the next character. WordPress code writes its SQL for the second case: `$wpdb->esc_like()` escapes `_`, `%` and `\` with a backslash, and `prepare()` leaves the quoting to the connection. A later `SET SESSION sql_mode` is not undone: it stays for the rest of the request. A plugin that switches the mode on for its own session, for example to import data with literal backslashes, makes every later query on that connection mean something else, including ones from other plugins. The list can be changed with the `incompatible_sql_modes` filter, but code should not depend on that. If you need a literal backslash, pass it through `prepare()` as a placeholder value.

## Wrong

```php
<?php
global $wpdb;
$wpdb->query( "SET SESSION sql_mode = CONCAT( @@SESSION.sql_mode, ',NO_BACKSLASH_ESCAPES' )" );
```

## Right

```php
<?php
global $wpdb;
$like = '%' . $wpdb->esc_like( 'C:\temp' ) . '%';
// phpcs:ignore WordPress.DB.DirectDatabaseQuery -- a one-off lookup for the example.
$ids = $wpdb->get_col( $wpdb->prepare( "SELECT ID FROM {$wpdb->posts} WHERE post_content LIKE %s", $like ) );
```

## Test

On 7.2 start with a server whose global `sql_mode` includes `NO_BACKSLASH_ESCAPES` and run `$wpdb->get_var( 'SELECT @@SESSION.sql_mode' )` in a plugin: the mode is not in the result. Then run the right query against a post containing `C:\temp`; it matches.

## Applies to

Plugins that change `sql_mode`, custom tables that store backslashes, and hosts with the mode set globally, on WordPress 7.2 and later.
