---
slug: directory-use-wordpress-bundled-libraries
title: "Plugin that bundles a library WordPress already ships"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/"
summary: "Plugins must use the copies of jQuery, PHPMailer, SimplePie and the other libraries that WordPress includes, and not bundle their own."
fix: "Enqueue the registered core handle and use APIs such as wp_mail() instead of a bundled copy."
aliases: ["Guideline 13", "bundle jQuery", "PHPMailer bundled", "SimplePie", "wp_enqueue_script jquery", "core library", "bundled library", "wp_mail"]
updated: 2026-12-20
---

## Why

Guideline 13 says WordPress includes libraries such as jQuery, Atom Lib, SimplePie, PHPMailer and PHPass, and that for security and stability reasons plugins may not include them in their own code. A copy in a plugin conflicts with the core copy and with other plugins, and security fixes in core do not reach it. The review team's list of common issues points to the default scripts handbook page for the JavaScript libraries and allows extra files that core does not have, but only those files, not a whole library for one file.

If code does not work with the bundled jQuery, the cause is usually a missing `noConflict` wrapper, not a need for another copy.

## Wrong

```php
<?php
wp_enqueue_script( 'acme-jquery', plugins_url( 'assets/vendor/jquery-3.7.1.min.js', __FILE__ ), array(), '3.7.1', true );
```

## Right

```php
<?php
wp_enqueue_script( 'acme-admin', plugins_url( 'assets/js/admin.js', __FILE__ ), array( 'jquery' ), ACME_VERSION, true );
```

## Test

Search the plugin package for file names such as jquery, PHPMailer and SimplePie, and for scripts that register a handle core already has. Remove the copies and confirm that the screens still work with the core handle.

## Applies to

Plugins submitted to WordPress.org. Use `wp_mail()` for mail and `fetch_feed()` for feeds instead of loading the underlying libraries yourself.
