---
slug: plugin-prepare-identifier-placeholder
title: "Table or column names inserted into prepare() by hand"
type: change
status: released
wordpress:
  min: "6.2"
source: "https://developer.wordpress.org/reference/classes/wpdb/prepare/"
summary: "WordPress 6.2 added the %i placeholder for table and column names, so identifiers no longer need string concatenation or %s, which quotes them as values and breaks the query."
fix: "Use %i for identifiers and %s, %d or %f for values in $wpdb->prepare(). Check allowed tables and columns yourself; %i only quotes."
aliases: ["%i", "identifier placeholder", "wpdb prepare table name", "column name", "table name", "SQL Identifier"]
updated: 2026-12-20
---

## Why

Placeholders were limited to values, so table and column names were joined into the SQL text, which is only safe for constants. A name that comes from a variable, such as a sort column, becomes an injection point, while `%s` wraps it in quotes and makes the SQL invalid. Since WordPress 6.2 `%i` escapes an identifier with backticks. Plugins that still run on older versions need a fixed allow-list of names instead.

## Wrong

```php
<?php
$sql = $wpdb->prepare(
	"SELECT * FROM {$table} WHERE {$column} = %s",
	$value
);
```

## Right

```php
<?php
$sql = $wpdb->prepare(
	'SELECT * FROM %i WHERE %i = %s',
	$table,
	$column,
	$value
);
```

## Test

Pass a column name that contains a backtick and confirm that it is escaped and the query fails safely instead of running extra SQL. Pass a normal name and compare the rows with the old query.

## Applies to

Code that targets WordPress 6.2 and later. Still validate which tables and columns a caller may name, because `%i` makes the SQL valid and safe but does not decide what the caller may read.
