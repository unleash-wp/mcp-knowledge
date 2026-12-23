---
slug: security-release-7-0-3-7-1-5-multisite-site-and-network-rights
title: "Multisite: creating sites and changing super admins need network rights"
type: ai-mistake
status: released
wordpress: {}
source: "https://wordpress.org/news/2026/11/wordpress-7-1-5-release/"
summary: "Releases 7.0.3, 7.1.1 and 7.1.5 fixed multisite privilege escalations: a user creating a site when registration is open, a site administrator network activating a plugin, and an administrator taking over a super admin through a preview. Network actions need network capabilities."
fix: "Check create_sites for new sites, manage_network_plugins for network plugins, edit_user for the target user, and is_super_admin() of the target when a role changes."
aliases: ["create_sites", "wpmu_create_blog", "is_super_admin", "network activate plugin", "manage_network_plugins", "multisite privilege escalation", "site administrator super admin", "multisite registration", "multisite capability"]
updated: 2026-12-20
---

## Why

On multisite the administrator of one site is not an administrator of the network. The capabilities that make the difference are `create_sites`, `manage_network_plugins`, `manage_network_users` and the meta capability `edit_user`, which refuses changes to a super admin for anyone who is not one. `promote_user` does not look at the target at all: it only maps to `promote_users`, so a role change needs an extra `is_super_admin( $target )` check. The three fixes had the same shape: an action that reached the whole network was allowed because the user held a site level capability, or because a feature (a signup form, a preview) skipped the check that the normal screen makes. In your own code, ask the capability of the level that the action changes. Creating a site from a front end form is a public action only when the network setting `registration` allows it; otherwise it needs `create_sites`.

## Wrong

```php
<?php
add_action( 'admin_post_acme_new_site', function () {
	if ( ! current_user_can( 'manage_options' ) ) {
		wp_die( 'No.' );
	}
	wpmu_create_blog( sanitize_text_field( $_POST['domain'] ), '/', 'New', get_current_user_id() );
} );
```

## Right

```php
<?php
add_action( 'admin_post_acme_new_site', function () {
	check_admin_referer( 'acme_new_site' );
	if ( ! current_user_can( 'create_sites' ) ) {
		wp_die( esc_html__( 'You are not allowed to create sites.', 'acme' ), '', array( 'response' => 403 ) );
	}
	wpmu_create_blog( sanitize_text_field( wp_unslash( $_POST['domain'] ?? '' ) ), '/', __( 'New site', 'acme' ), get_current_user_id() );
} );
```

## Test

Log in as the administrator of one site of a network and send the request. The wrong version creates a site. The right version answers 403.

## Applies to

Multisite networks only. See the entry on network wide changes guarded by `manage_options` for options, and use `is_super_admin()` only to tell who has all rights, not as a replacement for a capability.
