---
slug: security-release-7-1-5-sql-operators-and-second-order
title: "SQL injection through operators and through values read back from the database"
type: ai-mistake
status: released
wordpress: {}
source: "https://wordpress.org/news/2026/11/wordpress-7-1-5-release/"
summary: "Releases 7.0.2, 7.1.3 and 7.1.5 fixed SQL injection in WP_Meta_Query nested relation values, in the Customizer front page preview and in the WXR export, where a value stored earlier was put into a query. Placeholders cover values only, and stored data is not trusted."
fix: "Allow keywords such as relation, compare, order and orderby from a list in code, and run $wpdb->prepare() on every value, including one that you read from the database earlier."
aliases: ["second order sql injection", "wp_meta_query relation", "meta_query relation from request", "orderby from request", "compare operator injection", "sql order by user input", "stored value in query", "wpdb prepare stored data", "sql injection export"]
updated: 2026-12-20
---

## Why

Two shapes appear in these releases. The first is a keyword that a request controls: a `relation` value nested in a `meta_query`, an `orderby`, an `order` or a `compare`. A placeholder in `$wpdb->prepare()` stands for a value and cannot stand for `AND`, `OR`, `ASC` or a column name, so code that wants these from a request joins the text into the SQL. Core now cleans a nested `relation` itself; your own SQL needs its own list. The second is the second-order query: a value is stored safely, later read back and joined into a new query as if it were trusted. The database is not a trusted source, because whoever stored the value chose it. Prepare each query on its own, with every value as a placeholder, whatever its origin.

## Wrong

```php
<?php
global $wpdb;
$order = $_GET['order'] ?? 'ASC';
$slug  = get_option( 'acme_last_slug' );
$rows  = $wpdb->get_results(
	"SELECT ID FROM {$wpdb->posts} WHERE post_name = '{$slug}' ORDER BY post_date {$order}"
);
```

## Right

```php
<?php
global $wpdb;
$order = ( isset( $_GET['order'] ) && 'DESC' === strtoupper( sanitize_key( wp_unslash( $_GET['order'] ) ) ) ) ? 'DESC' : 'ASC';
$slug  = get_option( 'acme_last_slug' );
$rows  = $wpdb->get_results(
	$wpdb->prepare( "SELECT ID FROM {$wpdb->posts} WHERE post_name = %s ORDER BY post_date {$order}", $slug )
);
```

## Test

Run two checks separately. First store a slug with an apostrophe and look it up: the wrong version raises a database error, the right version finds the slug. Second request the page with `order=ASC, ID`: that is still valid SQL, so the wrong version sorts by a second column the caller chose; the right version accepts only `ASC` or `DESC`.

## Applies to

`$wpdb` calls, `meta_query`, `tax_query` and `orderby` built from request or stored data. See the entry on queries built by joining a request value for the basic rule.
