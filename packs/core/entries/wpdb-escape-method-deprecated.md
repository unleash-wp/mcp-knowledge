---
slug: wpdb-escape-method-deprecated
title: "wpdb::escape() is deprecated"
type: ai-mistake
status: released
wordpress:
  min: "3.6"
source: "https://developer.wordpress.org/reference/classes/wpdb/escape/"
summary: "$wpdb->escape() has been deprecated since WordPress 3.6 and never made a value safe on its own. Queries with values belong in $wpdb->prepare()."
fix: "Put a placeholder such as %s or %d in the query and pass the value to $wpdb->prepare()."
aliases: ["wpdb escape", "$wpdb->escape", "escape SQL value", "addslashes SQL", "deprecated wpdb method"]
signals:
  - match: '\$wpdb\s*->\s*escape\s*\('
    class: context
    language: php
    stripStrings: true
    condition: "Is this core's $wpdb, and not another object with a method of the same name?"
updated: 2026-12-24
---

## Why

The method only adds slashes. A value that is not inside quotes in the query is not protected by them at all, and WordPress writes a deprecation notice on every call. `$wpdb->prepare()` quotes and casts each value for its placeholder.

## Wrong

```php
<?php
global $wpdb;
$title = $wpdb->escape( $title );
$wpdb->get_results( "SELECT ID FROM $wpdb->posts WHERE post_title = '$title'" );
```

## Right

```php
<?php
global $wpdb;
$wpdb->get_results( $wpdb->prepare( "SELECT ID FROM $wpdb->posts WHERE post_title = %s", $title ) );
```

## Test

Turn on `WP_DEBUG` and run the code. No deprecation notice may show, and a title with a single quote must still be found.

## Applies to

Every call of `$wpdb->escape()`. `esc_sql()` is the replacement for the rare case where a query cannot use placeholders, and its result still has to sit inside quotes.
