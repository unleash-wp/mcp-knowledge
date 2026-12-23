---
slug: rest-register-meta-array-schema
title: "Array meta exposed to REST without an items schema"
type: guide
status: released
wordpress:
  min: "5.3"
source: "https://developer.wordpress.org/reference/functions/register_meta/"
summary: "Meta of type array that shows in REST must declare show_in_rest.schema.items; without it register_meta() fails and the field never appears."
fix: "Pass show_in_rest as an array with a schema whose items describe each entry."
aliases: ["register_post_meta", "register_meta", "show_in_rest schema", "meta array REST", "meta.items", "meta field REST"]
updated: 2026-12-20
---

## Why

`register_meta()` returns false and calls `_doing_it_wrong()` when a meta key of type `array` is exposed to REST without `show_in_rest.schema.items`. The key is then not registered at all and never shows up in the `meta` property. A scalar key only needs `show_in_rest => true`. The post type must also support `custom-fields`, or the `meta` property is not part of its REST schema.

## Wrong

```php
<?php
register_post_meta( 'acme_book', 'acme_chapters', array(
	'type'         => 'array',
	'single'       => true,
	'show_in_rest' => true,
) );
```

## Right

```php
<?php
register_post_meta( 'acme_book', 'acme_chapters', array(
	'type'         => 'array',
	'single'       => true,
	'show_in_rest' => array(
		'schema' => array(
			'items' => array( 'type' => 'string' ),
		),
	),
) );
```

## Test

With debugging on, load the site and expect no notice about `show_in_rest.schema.items`. Send a POST with `meta` set to an array of strings and read the post back to see the saved values.

## Applies to

`register_meta()`, `register_post_meta()` and `register_term_meta()`. Object meta takes its allowed keys from `show_in_rest.schema.properties`, and other keys are rejected.
