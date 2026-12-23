---
slug: debug-white-screen-critical-error
title: "White screen or critical error: find the cause without displaying errors to visitors"
type: guide
status: released
wordpress:
  min: "5.2"
source: "https://developer.wordpress.org/advanced-administration/debug/debug-wordpress/"
summary: "On a live site with a blank page or a critical error, write PHP errors to a log file instead of the page, then read the last fatal error to see what stopped the request."
fix: "Log errors to a file outside the web root, never to the public default in wp-content, keep them off the page, read the last fatal error line, and switch off the plugin it names."
aliases: ["white screen of death", "there has been a critical error", "critical error", "blank page", "site shows nothing", "site is broken", "500 error"]
updated: 2026-12-20
---

## Why

Since WordPress 5.2 a fatal PHP error shows the message about a critical error and, on a single site, WordPress sends the administrator a recovery mode link by mail. The mail names the plugin or theme. Without it, the log has the answer. `WP_DEBUG_LOG` writes errors to `wp-content/debug.log`, or to a path you give it. `WP_DEBUG_DISPLAY` set to `false` keeps error text off the page, and the other two constants do nothing unless `WP_DEBUG` is `true`. On a live site never show errors to visitors. Do not set `WP_DEBUG_LOG` to `true` there: that file is `wp-content/debug.log`, inside the web root, and anyone who guesses the address may read paths and data from it. Give it a path outside the web root and switch debugging off again when the cause is found.

These settings belong in `wp-config.php`, set by the site owner, and not in a plugin. In the 7.2 source `wp-settings.php` calls `wp_initial_constants()` at line 66, which defines `WP_DEBUG` when `wp-config.php` did not, and `wp_debug_mode()` at line 85, which applies the settings. Plugins load later, at line 610. A plugin that calls `error_reporting()`, `ini_set( 'display_errors' )` or `define( 'WP_DEBUG' )` therefore overrides the owner's choice, and the `define()` only causes a warning that the constant exists. Plugin Check reports all three. To react to debug mode, read `WP_DEBUG` and leave the setting alone.

## Wrong

```php
<?php
define( 'WP_DEBUG', true );
define( 'WP_DEBUG_DISPLAY', true );
```

## Right

```php
<?php
// Change the existing WP_DEBUG line, do not add a second one.
define( 'WP_DEBUG', true );
// Example path: the folder must exist, be writable and lie outside the web root.
define( 'WP_DEBUG_LOG', '/home/user/logs/wp-debug.log' );
define( 'WP_DEBUG_DISPLAY', false );
```

## Test

Reload the broken page once. The page shows no error text. The last `PHP Fatal error` line in the log names a file under `wp-content/plugins/` or `wp-content/themes/`. Deactivate that plugin (or rename its folder over SFTP), reload, and the page must load. Remove the three constants afterwards and delete the log.

## Applies to

`wp-config.php` already defines `WP_DEBUG` (usually as `false`): edit that line, because a second `define()` for the same constant raises a warning that visitors may see. Keep the constants above the line that says to stop editing. Recovery mode is not available on multisite, where the log is the main tool. If no log line appears, check that the log path is writable by the web server.
