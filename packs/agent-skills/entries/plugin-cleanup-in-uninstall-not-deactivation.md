---
slug: plugin-cleanup-in-uninstall-not-deactivation
title: "Data deleted on deactivation"
type: guide
status: released
wordpress:
  min: "2.7"
source: "https://developer.wordpress.org/plugins/plugin-basics/uninstall-methods/"
summary: "Deactivation is often temporary, so removing options or tables there destroys user data; cleanup belongs in uninstall.php, which runs only when the plugin is deleted."
fix: "Remove the cleanup from the deactivation hook and move it to uninstall.php guarded by WP_UNINSTALL_PLUGIN."
aliases: ["uninstall.php", "WP_UNINSTALL_PLUGIN", "register_uninstall_hook", "uninstall", "delete data", "register_deactivation_hook"]
updated: 2026-12-20
---

## Why

People deactivate plugins to test for conflicts and expect settings and content to be there on return. A deactivation hook that drops tables or deletes options turns that into data loss. WordPress runs `uninstall.php`, or the callback of `register_uninstall_hook()`, only when the plugin is deleted from the Plugins screen. `uninstall.php` is a separate entry point, so it should stop at once when `WP_UNINSTALL_PLUGIN` is not defined, and it removes only what the plugin created.

## Wrong

```php
<?php
register_deactivation_hook( __FILE__, function () {
	delete_option( 'acme_settings' );
	global $wpdb;
	$wpdb->query( "DROP TABLE IF EXISTS {$wpdb->prefix}acme_log" );
} );
```

## Right

```php
<?php
if ( ! defined( 'WP_UNINSTALL_PLUGIN' ) ) {
	exit;
}

delete_option( 'acme_settings' );
global $wpdb;
$wpdb->query( "DROP TABLE IF EXISTS {$wpdb->prefix}acme_log" );
```

## Test

Put the Right code in `uninstall.php`. Deactivate the plugin and confirm that the option and the table remain. Delete the plugin and confirm that both are gone and that nothing belonging to other plugins was removed.

## Applies to

Plugins that store options, tables, post meta or files. On multisite, loop over the sites in `uninstall.php` when the plugin stores per-site data.
