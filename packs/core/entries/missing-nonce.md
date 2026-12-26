---
slug: missing-nonce
title: "AJAX or form handler that changes data without a nonce check"
type: ai-mistake
status: released
wordpress:
  min: "4.7"
source: "https://developer.wordpress.org/apis/security/nonces/"
summary: "A handler that changes data must verify a nonce for its action, otherwise another site can trigger it through a logged-in user's browser (CSRF)."
fix: "Call check_ajax_referer() or check_admin_referer() before changing anything, and send the nonce with the request."
aliases: ["CSRF", "verify nonce", "nonce missing", "wp_verify_nonce", "check_ajax_referer", "secure form", "cross-site request forgery", "forged request", "protect a form", "admin form", "without page reload", "ajax form", "submit a form"]
signals:
  - match: '(?:\b(?:update_option|add_option|delete_option|update_post_meta|delete_post_meta|update_user_meta|wp_insert_post|wp_update_post|wp_delete_post|wp_trash_post|wp_delete_user|wp_update_user)|\$wpdb\s*->\s*(?:insert|update|delete))\s*\('
    class: context
    language: php
    condition: "Is the function a request handler that changes data without a nonce check?"
    unless: '\b(?:check_ajax_referer|check_admin_referer|wp_verify_nonce)\s*\(|^(?=[\s\S])(?![\s\S]*(?:\$_(?:POST|GET|REQUEST)\b|\b(?:wp_die|filter_input|check_admin_referer|check_ajax_referer|wp_verify_nonce|wp_send_json\w*|wp_safe_redirect|wp_redirect)\s*\())'
    unlessIn: function
    stripStrings: true
  # The SQL sits in a string or heredoc, so this signal reads strings: only a statement that starts with a write word.
  - match: '\$wpdb\s*->\s*query\s*\(\s*(?:\$wpdb\s*->\s*prepare\s*\(\s*)?(?:["'']|<<<[ \t]*["'']?\w+["'']?[ \t]*\r?\n)\s*(?:INSERT|UPDATE|DELETE|REPLACE|TRUNCATE|DROP|ALTER)\b'
    flags: 'i'
    class: context
    language: php
    condition: "Is the function a request handler that changes data without a nonce check?"
    unless: '\b(?:check_ajax_referer|check_admin_referer|wp_verify_nonce)\s*\(|^(?=[\s\S])(?![\s\S]*(?:\$_(?:POST|GET|REQUEST)\b|\b(?:wp_die|filter_input|check_admin_referer|check_ajax_referer|wp_verify_nonce|wp_send_json\w*|wp_safe_redirect|wp_redirect)\s*\())'
    unlessIn: function
  - match: 'wp_verify_nonce(?<=[;{}]\s{0,60}wp_verify_nonce)[ \t]*\((?![^;\n]*(?:\|\||&&|(?<!\?)\?(?!\?)|\b(?:or|and|xor)\b))[^;\n]{0,200}\)[ \t]*;'
    flags: 'i'
    class: certain
    language: php
    stripStrings: true
  - match: '\bif\s*\(\s*(?:isset|!\s*empty)\s*\(\s*\$_(?:GET|POST|REQUEST)\b\s*\[[^\]\n]{1,60}\]\s*\)\s*&&\s*!\s*wp_verify_nonce\s*\('
    class: context
    language: php
    condition: "Does the code go on when the nonce field is left out? The check then only runs for those who send one."
updated: 2026-12-26
---

## Why

A nonce ties a request to one user and one action for 12 to 24 hours. Without it, a page on another site can make a logged-in user's browser send the request to `admin-ajax.php` or `admin-post.php`. `check_ajax_referer()` and `check_admin_referer()` stop the request when the nonce is wrong. `wp_verify_nonce()` only returns a result, so a call whose result is ignored checks nothing. A test such as `isset( $_POST['_wpnonce'] ) && ! wp_verify_nonce( ... )` is no protection either: whoever leaves the field out passes it. The missing field must stop the request too, with `! isset( ... ) || ! wp_verify_nonce( ... )`. `check_ajax_referer()` with `false` as its third argument also returns instead of stopping, and then the result must be tested, as a truth value: the functions return `1` for a nonce up to 12 hours old, `2` for one between 12 and 24 hours and `false` for the rest, so `true === wp_verify_nonce( ... )` never matches and `1 === ...` refuses a valid nonce from the second half-day. A link or `GET` request that changes data needs a nonce too: `wp_nonce_url()` adds it, `check_admin_referer()` checks it. The page creates the nonce with `wp_create_nonce()` and sends it in the request, for example as `_ajax_nonce`. A nonce proves intent, not permission, so a capability check belongs next to it.

## Wrong

```php
<?php
add_action( 'wp_ajax_acme_save_title', 'acme_save_title' );

function acme_save_title() {
	update_option( 'acme_title', sanitize_text_field( wp_unslash( $_POST['title'] ?? '' ) ) );
	wp_send_json_success();
}
```

## Right

```php
<?php
add_action( 'wp_ajax_acme_save_title', 'acme_save_title' );

function acme_save_title() {
	check_ajax_referer( 'acme_save_title' );
	if ( ! current_user_can( 'manage_options' ) ) {
		wp_send_json_error( null, 403 );
	}
	update_option( 'acme_title', sanitize_text_field( wp_unslash( $_POST['title'] ?? '' ) ) );
	wp_send_json_success();
}
```

## Test

Send the request without the nonce field and expect a refusal, then send it with a nonce created for a different action and expect the same. Send it with the right nonce and expect success. Open a delete or toggle link without `_wpnonce` and expect a refusal.

## Applies to

Logged-in requests, actions that need a capability and changes to an account or a record always keep the nonce. The one exception is a form that a visitor who is not logged in, without any rights, may send and that writes only to the plugin's own storage, such as a contact form: there the nonce is the same for every guest and runs out after 12 to 24 hours, so on a cached page the form stops working. Use validation, a rate limit and a spam check instead. Handlers on `wp_ajax_{action}`, `admin_post_{action}` and form handlers in admin pages that save data. Handlers that only read public data need no nonce.
