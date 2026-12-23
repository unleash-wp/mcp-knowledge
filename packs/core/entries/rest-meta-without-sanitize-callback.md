---
slug: rest-meta-without-sanitize-callback
title: "Meta registered for REST without sanitize_callback or auth_callback"
type: security
status: released
wordpress:
  min: "4.9.8"
source: "https://developer.wordpress.org/reference/functions/register_meta/"
summary: "A meta key registered with show_in_rest can be written through the REST route of its object. A string is stored as sent, and without an auth_callback anyone who may edit the object may write it."
fix: "Register the key with a sanitize_callback that fits the field and an auth_callback that checks the object."
aliases: ["register_post_meta", "show_in_rest meta", "register_meta", "auth_callback", "sanitize_callback meta", "REST meta write", "register_term_meta", "protected meta"]
signals:
  - match: '\bregister_(?:post_|term_|comment_|user_)?meta\s*\([^;]{0,400}?[''"]show_in_rest[''"]\s*=>\s*true'
    class: context
    language: php
    unless: '[''"]sanitize_callback[''"]|[''"]type[''"]\s*=>\s*[''"](?:boolean|integer|number)[''"]'
    unlessIn: call
    condition: "Is the field text that the plugin prints later, and is no sanitizer registered for it?"
updated: 2026-12-20
---

## Why

A key registered with `show_in_rest` gets a second way in: the REST route of its object accepts it in the `meta` field of the request. The plugin's own form is not involved, so whatever it does to clean input is skipped.

Two questions decide what the route allows. Who may write? Core asks `current_user_can( 'edit_post_meta', $id, $key )`, and `register_meta()` answers it with your `auth_callback`. Without one it uses `__return_true` for a normal key, so everyone who may edit the object may write the value. For a key that starts with an underscore it uses `__return_false`, so the route refuses until you supply a callback. What is stored? A `string` type is only checked to be a string. Markup and line breaks pass through, and only the registered `sanitize_callback` can change them. Numbers and booleans are cast by the schema, so those need no callback.

## Wrong

```php
<?php
add_action( 'init', function () {
	register_post_meta(
		'page',
		'acme_internal_notes',
		array(
			'type'         => 'string',
			'single'       => true,
			'show_in_rest' => true,
		)
	);
} );
```

## Right

```php
<?php
add_action( 'init', function () {
	register_post_meta(
		'page',
		'acme_internal_notes',
		array(
			'type'              => 'string',
			'single'            => true,
			'show_in_rest'      => true,
			'sanitize_callback' => 'sanitize_textarea_field',
			'auth_callback'     => static function ( $allowed, $meta_key, $post_id ) {
				return current_user_can( 'edit_page', $post_id );
			},
		)
	);
} );
```

## Test

As a user who may edit the page, send `POST /wp-json/wp/v2/pages/{id}` with `{"meta":{"acme_internal_notes":"<b>one</b>\ntwo"}}` and read the value with `get_post_meta()`. The wrong version keeps the tags. The right version keeps the line break and drops the tags. A user who may not edit the page gets 403 in both cases.

## Applies to

`register_meta()` and its post, term, comment and user variants, for text fields. `sanitize_textarea_field()` keeps line breaks, `sanitize_text_field()` does not, `esc_url_raw()` fits a link. Core passes `sanitize_callback` the value, the key and the object type, and adds the subtype as a fourth argument if the meta was registered with one. `auth_callback` gets six arguments. A callback that is a PHP built-in such as `trim` rejects the extra arguments, so use a function written in PHP or a closure. Code that prints the value must still escape it.
