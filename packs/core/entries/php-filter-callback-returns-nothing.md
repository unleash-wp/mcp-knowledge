---
slug: php-filter-callback-returns-nothing
title: "A filter callback must return the value, or the filtered value becomes null"
type: ai-mistake
status: released
wordpress: {}
source: "https://developer.wordpress.org/plugins/hooks/filters/"
summary: "A function added with add_filter() that echoes, or ends without return, makes the filtered value null for everything that runs after it."
fix: "Return the (changed) first argument on every path of a filter callback; use add_action for code that only does something."
aliases: ["filter must return a value", "add_filter no return", "the_content returns empty", "filter returns null", "add_filter vs add_action", "filter callback echo"]
updated: 2026-12-20
---

## Why

`apply_filters()` passes the value to each callback and uses what the callback returns as the new value. A callback without a `return` returns null, and the page shows nothing, or a later callback receives null and, on PHP 8.1 and later, logs a deprecation for string functions. The same happens when one branch of an `if` returns and another falls through. A related slip is using `echo` inside a filter for `the_content` or `the_title`: the text appears in the wrong place, before the page. Code that only needs to react to an event belongs on an action, where the return value is ignored.

## Wrong

```php
<?php
add_filter( 'the_content', function ( $content ) {
	if ( is_singular( 'post' ) ) {
		$content .= '<p>Thanks for reading.</p>';
		return $content;
	}
} );
```

## Right

```php
<?php
add_filter( 'the_content', function ( $content ) {
	if ( is_singular( 'post' ) ) {
		$content .= '<p>' . esc_html__( 'Thanks for reading.', 'acme' ) . '</p>';
	}
	return $content;
} );
```

## Test

View a page that does not match the condition. In the wrong version its content is empty; in the right one it is unchanged. In PHP, `function f( $c ) { $c .= 'x'; } var_dump( f( 'a' ) );` prints NULL.

## Applies to

Every callback passed to `add_filter()`, including closures and class methods.
