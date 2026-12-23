---
slug: wp-debug-default-local-environment
title: "WP_DEBUG is on by default when the environment type is local"
type: change
status: released
topic: debugging-and-review
wordpress:
  min: "7.2"
source: "https://make.wordpress.org/core/2026/11/19/miscellaneous-developer-changes-in-wordpress-7-2/"
summary: "When WP_DEBUG is not defined, WordPress 7.2 sets it to true for the local environment type as it did for development; staging and production stay false."
fix: "Define WP_DEBUG, WP_DEBUG_DISPLAY and WP_DEBUG_LOG in wp-config.php if a local site must log instead of display or keep the old default."
aliases: ["WP_ENVIRONMENT_TYPE local", "WP_DEBUG default", "wp_initial_constants debug", "notices on local site 7.2", "WP_DEBUG_DISPLAY"]
updated: 2026-12-20
---

## Why

`wp_initial_constants()` used to switch `WP_DEBUG` on for the `development` environment type or an active development mode (`WP_DEVELOPMENT_MODE`). Since 7.2 `local` does too. It matters only for sites where `WP_ENVIRONMENT_TYPE` is `local`, as a constant or environment variable, and `WP_DEBUG` is not defined; a value in `wp-config.php` wins. `WP_DEBUG_DISPLAY` still defaults to true, so such a site now prints PHP notices, warnings and deprecations on screen. `wp_debug_mode()` still turns display off for REST, Ajax, XML-RPC and JSON requests. A plugin that was quiet on a local copy may now show warnings; fix the code, and do not hide them by turning debug off for everyone.

## Right

```php
<?php
// wp-config.php: keep debugging, write to the log, hide on screen.
define( 'WP_DEBUG', true );
define( 'WP_DEBUG_DISPLAY', false );
define( 'WP_DEBUG_LOG', true );
```

## Test

Set `WP_ENVIRONMENT_TYPE` to `local` without defining `WP_DEBUG` and check `WP_DEBUG` on 7.2: true. On 7.1 it is false.

## Applies to

Local development setups on WordPress 7.2 and later, for example wp-env or Local with the environment type set.
