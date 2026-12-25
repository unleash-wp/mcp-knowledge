---
slug: admin-action-without-capability-check
title: "Admin or AJAX handler that writes data without a capability check"
type: security
status: released
wordpress:
  min: "2.8"
source: "https://developer.wordpress.org/plugins/security/checking-user-capabilities/"
summary: "A handler that changes data must check current_user_can() for the action, because a nonce proves intent and not permission."
fix: "Call current_user_can() with the narrowest capability before the first write."
aliases: ["check permission", "capability check", "current_user_can", "privilege escalation", "admin_post", "administrators", "admins only", "menu item", "permissions"]
signals:
  - match: '(?:\b(?:update_option|add_option|delete_option|update_post_meta|delete_post_meta|update_user_meta|wp_insert_post|wp_update_post|wp_delete_post|wp_trash_post|wp_delete_user|wp_update_user)|\$wpdb\s*->\s*(?:insert|update|delete))\s*\('
    class: context
    language: php
    condition: "Is it an admin, admin-post or AJAX handler that writes without a capability check? Only a form for logged-out visitors that adds one entry of a fixed kind needs none."
    unless: '\b(?:current_user_can|user_can|current_user_can_for_blog)\s*\(|^(?=[\s\S])(?![\s\S]*(?:\$_(?:POST|GET|REQUEST)\b|\b(?:wp_die|filter_input|check_admin_referer|check_ajax_referer|wp_verify_nonce|wp_send_json\w*|wp_safe_redirect|wp_redirect)\s*\())'
    unlessIn: function
    stripStrings: true
  - match: '\bif\s*\(\s*is_admin\s*\(\s*\)\s*\)\s*\{[^}]{0,300}?\b(?:update_option|delete_option|add_option|wp_delete_\w+|wp_trash_post|wp_update_\w+|wp_insert_\w+|update_\w+_meta|delete_\w+_meta)\s*\('
    class: context
    language: php
    stripStrings: true
    condition: "Is is_admin() the only test of who may do this? It only says the request is for the admin area."
    unless: '\bcurrent_user_can\s*\('
    unlessIn: function
updated: 2026-12-24
---

## Why

Any logged-in user can send a request to `admin-post.php` or `admin-ajax.php`, subscribers included. A nonce is handed to every logged-in user who loads the page, and the Plugin Handbook says nonces should never be relied on for authorization or access control. Without `current_user_can()` the handler runs for every role. Choose the narrowest capability for the job: `manage_options` for site settings, `edit_post` with the post ID for one post, `delete_users` for users.

## Wrong

```php
<?php
add_action( 'admin_post_acme_reset', 'acme_reset' );

function acme_reset() {
	check_admin_referer( 'acme_reset' );
	delete_option( 'acme_settings' );
	wp_safe_redirect( admin_url() );
	exit;
}
```

## Right

```php
<?php
add_action( 'admin_post_acme_reset', 'acme_reset' );

function acme_reset() {
	check_admin_referer( 'acme_reset' );
	if ( ! current_user_can( 'manage_options' ) ) {
		wp_die( esc_html__( 'You are not allowed to do this.', 'acme' ), '', array( 'response' => 403 ) );
	}
	delete_option( 'acme_settings' );
	wp_safe_redirect( admin_url() );
	exit;
}
```

## Test

Log in as a subscriber, open a page that holds a valid nonce for the action, and send the request. It must end with a 403 answer and the option must stay unchanged.

## Applies to

Handlers on `admin_post_{action}`, `admin_action_{action}` and `wp_ajax_{action}`, and admin page callbacks that process a form. Read-only handlers need a capability check only when the data is private. `is_admin()` is no check: it only says the request goes to `wp-admin`, and it is true for `admin-ajax.php` and `admin-post.php` (they define `WP_ADMIN`), also for logged-out visitors, whose `wp_ajax_nopriv_` and `admin_post_nopriv_` actions are public.
