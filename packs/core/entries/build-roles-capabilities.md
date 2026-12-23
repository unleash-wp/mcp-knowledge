---
slug: build-roles-capabilities
title: "How to add a custom role or capability"
type: guide
status: released
wordpress:
  min: "5.0"
source: "https://developer.wordpress.org/plugins/users/roles-and-capabilities/"
summary: "Add a role or capability once on activation, not on every request, and always check with current_user_can() and a capability, never with a role name."
fix: "Call add_role() or WP_Role::add_cap() in the activation hook, check current_user_can( 'your_cap' ), and remove them in uninstall.php."
aliases: ["custom user role", "user role", "new role", "add capability", "limited abilities", "permissions", "add_role", "custom capability", "add a custom user role with limited abilities", "administrators only"]
updated: 2026-12-20
---

## Why

Roles and capabilities live in the database (the `user_roles` option), so add them once when the plugin is activated, not on `init`. `add_role()` does nothing when the role exists, so changes to the capability list need `get_role()` and `add_cap()` or `remove_cap()`. Give your own feature its own capability, for example `acme_manage_reports`, and add it to the roles that should have it, administrators included. Check the capability, never the role: `current_user_can( 'acme_manage_reports' )` works for any role that holds it. Remove the role and the capability in `uninstall.php`, after moving its users to another role.

## Right

```php
<?php
register_activation_hook(
	__FILE__,
	function () {
		add_role(
			'acme_reporter',
			'Acme Reporter',
			array(
				'read'                => true,
				'acme_manage_reports' => true,
			)
		);
		$admin = get_role( 'administrator' );
		if ( $admin ) {
			$admin->add_cap( 'acme_manage_reports' );
		}
	}
);

// Everywhere else:
// phpcs:ignore WordPress.WP.Capabilities.Unknown -- Own capability, added on activation.
if ( ! current_user_can( 'acme_manage_reports' ) ) {
	wp_die( esc_html__( 'You are not allowed to do this.', 'acme' ), '', array( 'response' => 403 ) );
}
```

## Test

After activation list the role with `wp role list` and the capability with `wp cap list administrator`. Log in as the new role and call a protected screen: it must work. Log in as a subscriber: 403.

## Applies to

Plugins that need their own permission level. A role is only a named set of capabilities. Core capabilities that work on one post (`edit_post`) are mapped by `map_meta_cap` and take the post ID as the second argument.
