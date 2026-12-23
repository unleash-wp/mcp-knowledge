---
slug: plugin-review-check-each-entry-point
title: "Reviewing a plugin or theme for vulnerabilities, step 2: the five checks per way in"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/apis/security/"
summary: "In a review for vulnerabilities each way in needs the same five answers in a fixed order: who may call it, is the request intended, is the input checked, is the data safe, is the output escaped."
fix: "Take each entry point from the list and check, in this order: capability or permission_callback, nonce, validate and sanitize, prepare, escape late."
aliases: ["review a plugin for vulnerabilities", "audit a theme", "review a handler", "is this form safe", "five checks per handler"]
updated: 2026-12-20
---

## Why

A flaw usually needs only one missing answer. A nonce proves intent, not permission, so the order matters: first the person (`current_user_can()` or the `permission_callback` of a REST route), then the request (nonce), then the data. Input is unslashed and sanitized or validated when it arrives. Database values go through `$wpdb->prepare()`. Output is escaped as late as possible, at the moment it is printed. Where the check sits: a `wp_ajax_nopriv_*` handler has no WordPress check at all, so the handler itself must decide whether a visitor may do this. A REST route does it in its `permission_callback`, and `__return_true` there means the route is public on purpose. Read the matching entries for each missing answer, for example `admin-action-without-capability-check`, `missing-nonce`, `unprepared-query` and `unescaped-request-output`.

## Wrong

```php
<?php
add_action( 'admin_post_acme_save', 'acme_save' );

function acme_save() {
	check_admin_referer( 'acme_save' );
	update_option( 'acme_title', $_POST['title'] );
}
```

## Right

```php
<?php
add_action( 'admin_post_acme_save', 'acme_save' );

function acme_save() {
	if ( ! current_user_can( 'manage_options' ) ) {
		wp_die( esc_html__( 'You are not allowed to do this.', 'acme' ), '', array( 'response' => 403 ) );
	}
	check_admin_referer( 'acme_save' );
	$title = isset( $_POST['title'] ) ? sanitize_text_field( wp_unslash( $_POST['title'] ) ) : '';
	update_option( 'acme_title', $title );
	wp_safe_redirect( admin_url( 'options-general.php?page=acme' ) );
	exit;
}
```

## Test

For each entry point, call it as a visitor, as a subscriber and without the nonce. Only the intended role with a valid nonce may succeed. Then send a value with quotes and tags and check that it is stored and shown without breaking the page.

## Applies to

Every handler on the list from `plugin-review-list-entry-points`: AJAX, `admin-post`, REST routes, shortcodes and settings forms. Read-only handlers still need the permission answer when the data is private.
