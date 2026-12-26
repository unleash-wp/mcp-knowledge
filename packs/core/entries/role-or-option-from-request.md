---
slug: role-or-option-from-request
title: "User role or option name taken from the request"
type: security
status: released
wordpress:
  min: "3.6"
source: "https://developer.wordpress.org/reference/functions/wp_update_user/"
summary: "A handler that writes a role or an option name straight from the request lets a low-privileged user give themselves the administrator role or change any option."
fix: "Check the capability for the target user, accept only roles from a fixed list, and write only option names that you list."
aliases: ["privilege escalation", "update_option user input", "wp_update_user role", "set_role", "role from POST", "CWE-269", "CWE-266"]
signals:
  - match: '\bwp_(?:update|insert)_user\s*\([^;]{0,200}?[''"]role[''"]\s*=>\s*(?:\$_(?:GET|POST|REQUEST)\b|sanitize_[a-z_]+\s*\(\s*(?:wp_unslash\s*\(\s*)?\$_(?:GET|POST|REQUEST)\b)'
    class: context
    language: php
    condition: "Is the role value from the request and not checked against a fixed list?"
  - match: '\bupdate_option\s*\(\s*(?:sanitize_[a-z_]+\s*\(\s*)?(?:wp_unslash\s*\(\s*)?\$_(?:GET|POST|REQUEST)\b'
    class: context
    language: php
    condition: "Is the option name from the request and not checked against a fixed list?"
  - match: '->(?:set_role|add_role)\s*\(\s*(?:sanitize_[a-z_]+\s*\(\s*)?(?:wp_unslash\s*\(\s*)?\$_(?:GET|POST|REQUEST)\b'
    class: context
    language: php
    condition: "Is the role value from the request and not checked against a fixed list?"
  - match: '[''"]role[''"]\s*(?:=>|\]\s*=(?!=))\s*(?:sanitize_[a-z_]+\s*\(\s*)?(?:wp_unslash\s*\(\s*)?\$_(?:GET|POST|REQUEST)\b'
    class: context
    language: php
    condition: "Does this array reach wp_insert_user() or wp_update_user() without a check of the role against a fixed list?"
    unless: '^(?![\s\S]*\bwp_(?:insert|update)_user\s*\(\s*\$)|\bin_array\s*\('
    unlessIn: function
  - match: '->(?:set_role|add_role)\s*\(\s*(?:sanitize_[a-z_]+\s*\(\s*)?\$(?!_)\w+'
    class: context
    language: php
    stripStrings: true
    condition: "Does the role in the variable come from the request, without a check against a fixed list?"
    unless: '^(?![\s\S]*(?:\$_(?:GET|POST|REQUEST)\b|->\s*get_param\s*\())|\b(?:in_array|array_key_exists|array_intersect_key)\s*\('
    unlessIn: function
  - match: '[''"]role[''"]\s*(?:=>|\]\s*=(?!=))\s*(?:sanitize_[a-z_]+\s*\(\s*)?(?:wp_unslash\s*\(\s*)?\$(?!_)\w+'
    class: context
    language: php
    condition: "Does the role in the variable come from the request and reach wp_insert_user() or wp_update_user(), without a check against a fixed list?"
    unless: '^(?![\s\S]*\bwp_(?:insert|update)_user\s*\()|^(?![\s\S]*(?:\$_(?:GET|POST|REQUEST)\b|->\s*get_param\s*\())|\bin_array\s*\('
    unlessIn: function
  # The lookbehind leaves out a loop over a fixed list, `foreach ( $fields as $field )`, right before the call.
  - match: '\b(?:update|add)_option(?<!\bforeach\s{0,4}\(\s{0,4}(?:\$(?!_)[\w>-]{1,60}\s{1,4}as\s{1,4}|(?:array\s{0,4}\(|\[|self::|static::)[^;{}]{0,100}?\s{1,4}as\s{1,4}(?:\$\w{1,40}\s{0,4}=>\s{0,4})?)\$\w{1,40}\s{0,4}\)\s{0,4}\{?[^{}]{0,150}?(?:update|add)_option)\s*\(\s*(?:sanitize_[a-z_]+\s*\(\s*)?\$(?!_)\w+\s*(?:\)\s*)?,'
    class: context
    language: php
    stripStrings: true
    condition: "Does the option name in the variable come from the request, without a check against a fixed list?"
    unless: '^(?![\s\S]*(?:\$_(?:GET|POST|REQUEST)\b|->\s*get_param\s*\())|\b(?:in_array|array_key_exists|array_intersect_key)\s*\('
    unlessIn: function
updated: 2026-12-26
---

## Why

Forms often send the role or the option name as a field, and a hidden field or a changed request can carry a different value. A nonce and a login only show that the user is who they are, not that they may do this. If the handler accepts `administrator` as a role, or lets the sender pick which option to overwrite, a subscriber can take over the site. Options such as `default_role`, `users_can_register` and `active_plugins` have this effect. The meta capability `promote_user` maps to `promote_users` and ignores the user ID, so it says that the current user may change roles, not which users or which roles. The list of roles the handler accepts has to be fixed in code.

## Wrong

```php
<?php
add_action( 'wp_ajax_acme_set_role', 'acme_set_role' );

function acme_set_role() {
	check_ajax_referer( 'acme_set_role' );
	wp_update_user(
		array(
			'ID'   => absint( $_POST['user_id'] ?? 0 ),
			'role' => sanitize_key( wp_unslash( $_POST['role'] ?? '' ) ),
		)
	);
	wp_send_json_success();
}
```

## Right

```php
<?php
add_action( 'wp_ajax_acme_set_role', 'acme_set_role' );

function acme_set_role() {
	check_ajax_referer( 'acme_set_role' );
	$user_id = absint( $_POST['user_id'] ?? 0 );
	$role    = sanitize_key( wp_unslash( $_POST['role'] ?? '' ) );
	if ( ! current_user_can( 'promote_user', $user_id ) || ! in_array( $role, array( 'subscriber', 'contributor' ), true ) ) {
		wp_send_json_error( null, 403 );
	}
	wp_update_user(
		array(
			'ID'   => $user_id,
			'role' => $role,
		)
	);
	wp_send_json_success();
}
```

## Test

Log in as a user without `promote_users` and send the request with your own ID and `administrator` as role. The wrong version makes you administrator. The right version answers 403, also for a role that is not in the list when sent by an administrator.

## Applies to

Handlers that write roles, capabilities or options from request values: AJAX, REST, form posts and import tools. Settings that belong to your plugin go through `register_setting()` with a sanitize callback, so the option name is fixed in code.
