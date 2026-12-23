---
slug: network-action-with-manage-options
title: "Network-wide change guarded by manage_options"
type: security
status: released
wordpress:
  min: "3.6"
source: "https://developer.wordpress.org/reference/functions/current_user_can/"
summary: "On multisite every site administrator has manage_options for their own site. A change that affects the whole network, such as update_site_option(), needs manage_network_options."
fix: "Check manage_network_options, or is_super_admin(), for network settings and network admin screens."
aliases: ["manage_network_options", "is_super_admin", "update_site_option", "update_network_option", "multisite administrator", "network admin page", "super admin", "multisite capability", "multisite", "network wide", "network settings"]
signals:
  - match: 'current_user_can\s*\(\s*[''"]manage_options[''"]\s*\)[\s\S]{0,400}?\b(?:update|add|delete)_(?:site|network)_option\s*\('
    class: context
    language: php
    unless: 'manage_network|is_super_admin|is_multisite'
    unlessIn: function
    condition: "Does the handler also run for site administrators on a network?"
updated: 2026-12-20
---

## Why

In a network each site has its own administrators, and they hold `manage_options` for that site. The capabilities that belong to the network, such as `manage_network_options`, `manage_network_plugins` and `manage_network_users`, are only held by super admins. If a handler writes a network option, or changes something every site sees, and checks only `manage_options`, an administrator of the smallest site can change settings for all of them. The mistake is easy to make because the code works on a single site, where `manage_options` is the right check.

## Wrong

```php
<?php
add_action( 'admin_post_acme_network_save', 'acme_network_save' );

function acme_network_save() {
	check_admin_referer( 'acme_network_save' );
	if ( ! current_user_can( 'manage_options' ) ) {
		wp_die( '', '', array( 'response' => 403 ) );
	}
	update_site_option( 'acme_api_url', esc_url_raw( wp_unslash( $_POST['api_url'] ?? '' ) ) );
}
```

## Right

```php
<?php
add_action( 'admin_post_acme_network_save', 'acme_network_save' );

function acme_network_save() {
	check_admin_referer( 'acme_network_save' );
	if ( ! current_user_can( 'manage_network_options' ) ) {
		wp_die( '', '', array( 'response' => 403 ) );
	}
	update_site_option( 'acme_api_url', esc_url_raw( wp_unslash( $_POST['api_url'] ?? '' ) ) );
}
```

## Test

On a network, log in as the administrator of a sub-site, who is not a super admin, and send the form. The wrong version saves the option, the right one answers 403. Run the same request as a super admin and expect it to succeed.

## Applies to

Handlers, REST routes and network admin pages that write site options, create or delete sites, or change plugins or users network-wide. Settings of one site stay under `manage_options`. A plugin that also runs on single sites can ask `is_multisite()` first: only on a network does the network capability exist and apply, and on a single site `manage_options` stays the right check.
