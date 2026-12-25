---
slug: unprepared-query
title: "Database query built by joining a request value into the SQL string"
type: ai-mistake
status: released
wordpress:
  min: "2.5"
source: "https://developer.wordpress.org/reference/classes/wpdb/prepare/"
summary: "Values must reach $wpdb as placeholders through $wpdb->prepare(); joining them into the SQL string is SQL injection."
fix: "Write %d, %f or %s placeholders without quotes and pass the values to $wpdb->prepare()."
aliases: ["SQL Injection", "SQL-Injection", "wpdb prepare", "secure database query", "sql injection", "$wpdb->query", "database query", "user input in a query", "SQL query", "raw query"]
signals:
  - match: '\$wpdb\s*->\s*(?:query|get_results|get_var|get_row|get_col)\s*\(\s*(?:(?:"[^"]{0,300}"|''[^'']{0,300}''|\$wpdb\s*->\s*\w+|\$\w*table\w*)\s*\.\s*){1,6}(?!\$wpdb\b|\$\w*table|(?:absint|intval|esc_sql)\b|[A-Z][A-Z0-9_]+\b)[$a-zA-Z_]'
    class: context
    language: php
    condition: "Is a value joined into the query text that is not an integer cast, a table name or a placeholder?"
  - match: '\$wpdb\s*->\s*(?:query|get_results|get_var|get_row|get_col)\s*\(\s*(?:"[^"]{0,300}"|''[^'']{0,300}'')\s*\.\s*\$_(?:GET|POST|REQUEST|COOKIE)\b'
    class: certain
    language: php
  - match: '\$wpdb\s*->\s*(?:prepare|query|get_results|get_var|get_row|get_col)\s*\(\s*"[^"]{0,300}?(?<!\[\s{0,3})\$_(?:GET|POST|REQUEST|COOKIE)\b'
    class: certain
    language: php
  - match: '\$wpdb\s*->\s*(?:prepare|query|get_results|get_var|get_row|get_col)\s*\(\s*"[^"]{0,300}?\$(?!wpdb\b|\w*table)[a-zA-Z_]'
    class: context
    language: php
    condition: "Is the interpolated variable anything other than a trusted table name or an integer cast?"
  - match: '\$wpdb\s*->\s*(?:query|get_results|get_var|get_row|get_col)\s*\(\s*\$\w+\s*[,)]'
    class: context
    language: php
    condition: "Was the variable built without $wpdb->prepare()?"
    unless: '\$wpdb\s*->\s*prepare\s*\('
    unlessIn: function
  - match: '\$wpdb\s*->\s*(?:prepare|query|get_results|get_var|get_row|get_col)\s*\(\s*(?:(?:"[^"]{0,300}"|\''[^\'']{0,300}\''|\$wpdb\s*->\s*\w+|\$\w*table\w*)\s*\.\s*){1,6}(?:wp_unslash\s*\(\s*)?\$_(?:GET|POST|REQUEST|COOKIE)\b'
    class: certain
    language: php
    unless: '\b(?:in_array|array_key_exists)\s*\(\s*(?:wp_unslash\s*\(\s*)?\$_'
    unlessIn: function
  - match: '\$wpdb\s*->\s*\w{5,11}\s*\(\s*sprintf\s*\(\s*(?![^;]{0,300}?(?<!%)%[0-9$]{0,4}[dfF])(?:"[^"]{0,300}"|\''[^\n]{0,300}?\''(?=\s*,))\s*,\s*(?:(?:(?:\$wpdb\s*->\s*\w+|\$\w*table\w*|(?:absint|intval)\s*\([^()]{0,60}\)|\(\s*int\s*\)[^,;()]{1,60}|[0-9]+)|\$\w+)\s*,\s*){0,6}(?:wp_unslash\s*\(\s*)?\$_(?:GET|POST|REQUEST|COOKIE)\b'
    class: certain
    language: php
    unless: '\b(?:in_array|array_key_exists)\s*\(\s*(?:wp_unslash\s*\(\s*)?\$_'
    unlessIn: function
  - match: '(?:=|<|>|\bIN\s*\(|\bLIMIT|\bBY)\s*["\'']\s*\.\s*esc_sql\s*\(\s*(?:wp_unslash\s*\(\s*)?\$_(?:GET|POST|REQUEST|COOKIE)\b'
    flags: 'i'
    class: certain
    language: php
    unless: '\b(?:in_array|array_key_exists)\s*\(\s*(?:wp_unslash\s*\(\s*)?\$_'
    unlessIn: function
  - match: '\$wpdb\s*->\s*\w{5,11}\s*\(\s*sprintf\s*\(\s*(?=[^;]{0,300}?(?<!%)%(?:[0-9]\$)?\''?s)(?:"[^"]{0,300}"|\''[^\n]{0,300}?\''(?=\s*,))\s*,\s*(?:(?:\$wpdb\s*->\s*\w+|\$\w*table\w*|(?:absint|intval)\s*\([^()]{0,60}\)|\(\s*int\s*\)[^,;()]{1,60}|[0-9]+)\s*,\s*){0,6}(?!\$wpdb\b|\$\w*table|(?:absint|intval)\b|[A-Z][A-Z0-9_]+\b)[$a-zA-Z_]'
    class: context
    language: php
    condition: "Can a value from outside reach this sprintf() without a cast or a fixed list? sprintf() does not escape."
    unless: '\b(?:in_array|array_key_exists)\s*\('
    unlessIn: function
  - match: '(?:=|<|>|\bIN\s*\(|\bLIMIT|\bBY)\s*["\'']\s*\.\s*esc_sql\s*\(\s*'
    flags: 'i'
    class: context
    language: php
    condition: "esc_sql() only protects a value inside quotes. Is this one quoted, a number cast or from a fixed list?"
    unless: '\b(?:in_array|array_key_exists|sanitize_sql_orderby|absint|intval)\s*\('
    unlessIn: function
  - match: '\$wpdb\s*->\s*prepare\s*\(\s*(?:(?:"[^"]{0,300}"|\''[^\'']{0,300}\''|\$wpdb\s*->\s*\w+|\$\w*table\w*)\s*\.\s*){1,6}(?!\$wpdb\b|\$\w*table|(?:absint|intval|esc_sql|str_repeat)\b|implode\s*\([^$;]{0,40}array_fill|[A-Z][A-Z0-9_]+\b)[$a-zA-Z_]'
    class: context
    language: php
    condition: "Is a value joined into the prepare() text that is not an integer cast, a table name or a list of placeholders?"
  - match: '\$wpdb\s*->\s*prepare\s*\(\s*\$(?!wpdb\b|\w*table)\w+\s*[,)]'
    class: context
    language: php
    condition: "Is the query text in this variable fixed, with placeholders for every value?"
    unless: '^(?![\s\S]*\$_(?:GET|POST|REQUEST|COOKIE))'
    unlessIn: function
  - match: '\$wpdb\s*->\s*\w{5,11}\s*\(\s*sprintf\s*\(\s*(?![^;]{0,300}?(?<!%)%[0-9$]{0,4}[dfF])(?:"[^"]{0,300}"|\''[^\n]{0,300}?\''(?=\s*,))\s*,\s*(?:(?:(?:\$wpdb\s*->\s*\w+|\$\w*table\w*|(?:absint|intval)\s*\([^()]{0,60}\)|\(\s*int\s*\)[^,;()]{1,60}|[0-9]+)|\$\w+)\s*,\s*){0,6}(?:wp_unslash\s*\(\s*)?\$_(?:GET|POST|REQUEST|COOKIE)\b'
    class: context
    language: php
    condition: "Is this request value compared with a fixed list before it reaches the query?"
  - match: '(?:=|<|>|\bIN\s*\(|\bLIMIT|\bBY)\s*["\'']\s*\.\s*esc_sql\s*\(\s*(?:wp_unslash\s*\(\s*)?\$_(?:GET|POST|REQUEST|COOKIE)\b'
    flags: 'i'
    class: context
    language: php
    condition: "Is this request value compared with a fixed list before it reaches the query?"
updated: 2026-12-24
---

## Why

`query()`, `get_results()`, `get_var()`, `get_row()` and `get_col()` send the string exactly as given. Only `prepare()` escapes values, so a value joined or interpolated into the string is a SQL injection. Do not wait for a warning: `prepare()` raises its own notice, for example when the query has no placeholder or the argument count is wrong, and the other methods raise nothing. Placeholders are `%d`, `%f` and `%s`, written without quotes. Since WordPress 6.2, `%i` also covers identifiers such as column names. A literal `%` in a `LIKE` pattern is passed as a value built with `$wpdb->esc_like()`.

## Wrong

```php
<?php
global $wpdb;
$rows = $wpdb->get_results(
	"SELECT ID FROM {$wpdb->posts} WHERE post_author = " . $_GET['author']
);
```

## Right

```php
<?php
global $wpdb;
$rows = $wpdb->get_results(
	$wpdb->prepare(
		"SELECT ID FROM {$wpdb->posts} WHERE post_author = %d",
		absint( $_GET['author'] ?? 0 )
	)
);
```

## Test

Pass `0 OR 1=1` as the value. The result must not contain rows of other authors. With `SAVEQUERIES` on, the logged query ends in `post_author = 0`.

## Applies to

Every `$wpdb` call that takes a SQL string. The table properties `$wpdb->posts` and `$wpdb->prefix` are safe to interpolate. Calls that need no values, for example a fixed `SELECT COUNT(*)`, need no `prepare()`.
