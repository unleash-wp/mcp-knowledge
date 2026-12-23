---
slug: admin-user-created-in-code
title: "Code that creates an administrator without checking who runs it"
type: security
status: released
wordpress: {}
source: "https://developer.wordpress.org/reference/functions/wp_insert_user/"
summary: "wp_insert_user() or wp_create_user() that gives the role administrator, in code with no capability check, creates an account for whoever triggers it; hidden admin accounts are a common way to keep access to a hacked site."
fix: "Create administrators only from a screen or command that checks current_user_can( 'create_users' ), and never silently on page load or activation."
aliases: ["create admin user", "hidden administrator", "wp_insert_user administrator", "wp_create_user", "set_role administrator", "backdoor admin account"]
signals:
  - match: '(?:[''"]role[''"]\s*=>|->(?:set_role|add_role)\s*\()\s*[''"]administrator[''"]'
    class: context
    language: php
    unless: 'current_user_can\s*\(|is_super_admin\s*\(|user_can\s*\('
    unlessIn: function
    condition: "Is this code meant to create administrators, and who can run it? A page load, an init hook or a plugin activation must not."
updated: 2026-12-20
---

## Why

An account with the role administrator can change every file and setting. Code that creates one when a page loads, when a plugin is activated or when a URL is called gives that power to whoever triggers it, and an account added quietly by a hacker survives a password reset. Real tools that create administrators do it from a screen or command only an administrator can use.

## Wrong

```php
<?php
add_action( 'init', function () {
	wp_insert_user( array( 'user_login' => 'acme_support', 'user_pass' => wp_generate_password(), 'role' => 'administrator' ) );
} );
```

## Right

```php
<?php
function acme_add_editor_user( $login, $email ) {
	if ( ! current_user_can( 'create_users' ) ) {
		return new WP_Error( 'acme_forbidden', __( 'You are not allowed to do this.', 'acme' ) );
	}
	return wp_insert_user(
		array(
			'user_login' => sanitize_user( $login ),
			'user_email' => sanitize_email( $email ),
			'user_pass'  => wp_generate_password( 24 ),
			'role'       => 'editor',
		)
	);
}
```

## Test

List the users of the site and check the administrators: each one must be a person you know. Search the code for `administrator` next to `wp_insert_user`, `wp_create_user` and `set_role`, and read who can reach each one.

## Applies to

All PHP code. Installers and test helpers legitimately create an administrator once; they run from a command line or after a check of the caller. This is not a malware scan.
