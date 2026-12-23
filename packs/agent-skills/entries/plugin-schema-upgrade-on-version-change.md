---
slug: plugin-schema-upgrade-on-version-change
title: "Database changes only in the activation hook"
type: guide
status: released
wordpress:
  min: "2.0"
source: "https://developer.wordpress.org/reference/functions/dbdelta/"
summary: "The activation hook does not run when a plugin is updated, so schema changes need a stored version that is compared on load and an upgrade routine that runs when it is behind."
fix: "Store a db version option, compare it with the code version early in the request, and run dbDelta() when it differs."
aliases: ["dbDelta", "database version", "plugin update migration", "database upgrade", "Migration", "alter table"]
updated: 2026-12-20
---

## Why

Activation runs once when the plugin is switched on. A site that updates the plugin files, through the updater or by copying them, never activates it again, so a new column or table added in version 2 exists only on fresh installs. Existing sites then fail with database errors on the first query that uses it. Keep the schema version in an option, compare it on `plugins_loaded` or `admin_init`, and run the upgrade when it is behind. `dbDelta()` is safe to repeat, but needs `wp-admin/includes/upgrade.php`.

## Wrong

```php
<?php
register_activation_hook( __FILE__, 'acme_install_tables' );
```

## Right

```php
<?php
const ACME_DB_VERSION = '2';

function acme_maybe_upgrade() {
	if ( get_option( 'acme_db_version' ) === ACME_DB_VERSION ) {
		return;
	}
	require_once ABSPATH . 'wp-admin/includes/upgrade.php';
	acme_install_tables();
	update_option( 'acme_db_version', ACME_DB_VERSION );
}
add_action( 'plugins_loaded', 'acme_maybe_upgrade' );
register_activation_hook( __FILE__, 'acme_maybe_upgrade' );
```

## Test

Install the old version, add data, replace the files with the new version without activating, and load a page. The new column must exist and the data must be intact. A second load must not run the upgrade again.

## Applies to

Plugins with custom tables or stored data formats. Keep upgrade steps small and safe to run twice, because two requests can start them together.
