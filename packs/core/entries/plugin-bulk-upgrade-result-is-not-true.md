---
slug: plugin-bulk-upgrade-result-is-not-true
title: "Plugin_Upgrader::bulk_upgrade() returns an array for an updated plugin, true means nothing was updated"
type: ai-mistake
status: released
topic: plugin-basics
wordpress: {}
source: "https://developer.wordpress.org/reference/classes/plugin_upgrader/bulk_upgrade/"
summary: "Code that checks the results of bulk_upgrade() with true === $result reports every updated plugin as failed, because true stands for a plugin that was already up to date."
fix: "Treat an array as updated, true as already up to date, and WP_Error or false as failed."
aliases: ["bulk_upgrade", "Plugin_Upgrader", "bulk_upgrade return value", "true === $result", "update plugins from code", "plugin update REST route", "up_to_date", "Automatic_Upgrader_Skin"]
updated: 2026-12-25
---

## Why

`bulk_upgrade()` returns one result for each plugin file, and the values do not mean what their names suggest:

- an array with data about the installed files: the plugin was updated
- `true`: no update was offered for this plugin, so nothing happened
- a `WP_Error` or `false`: the update failed

A check for `true` is therefore wrong in both directions. The method can also return `false` instead of the list when it cannot connect to the filesystem, and it stops after the first plugin whose result is `false`, so later plugins can be missing from the list.

`upgrade()` for a single plugin is different: it returns `true` after a successful update.

## Wrong

```php
<?php
function mytest_updated_plugins( array $files ): array {
	require_once ABSPATH . 'wp-admin/includes/admin.php';
	require_once ABSPATH . 'wp-admin/includes/class-wp-upgrader.php';

	$upgrader = new Plugin_Upgrader( new Automatic_Upgrader_Skin() );
	$results  = $upgrader->bulk_upgrade( $files );

	return array_keys( array_filter( (array) $results, fn( $result ) => true === $result ) );
}
```

## Right

```php
<?php
function mytest_updated_plugins( array $files ): array {
	require_once ABSPATH . 'wp-admin/includes/admin.php';
	require_once ABSPATH . 'wp-admin/includes/class-wp-upgrader.php';

	$upgrader = new Plugin_Upgrader( new Automatic_Upgrader_Skin() );
	$results  = $upgrader->bulk_upgrade( $files );

	return array_keys( array_filter( (array) $results, 'is_array' ) );
}
```

## Test

On a test website, install an old version of a plugin from the plugin directory and a plugin that is up to date. Call `wp_update_plugins()`, then the function with both plugin files. Wrong returns only the plugin that was already up to date. Right returns only the one that was updated.

## Applies to

`Plugin_Upgrader::bulk_upgrade()` in your own update routes, commands and scheduled tasks. The code that calls it has to check the rights first, for example with `current_user_can( 'update_plugins' )`.
