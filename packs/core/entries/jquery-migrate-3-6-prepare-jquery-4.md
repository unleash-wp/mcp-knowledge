---
slug: jquery-migrate-3-6-prepare-jquery-4
title: "WordPress 7.2 ships jQuery Migrate 3.6.0 to prepare for jQuery 4"
type: guide
status: released
topic: plugin-basics
wordpress: {}
source: "https://make.wordpress.org/core/2026/11/17/preparing-for-jquery-4-with-wordpress-7-2/"
summary: "WordPress 7.2 updates jQuery Migrate to 3.6.0 so deprecation notices show code that jQuery 4 will not support; the jQuery update is planned for 7.3 and Migrate is to be off by default around the end of 2027."
fix: "Run your admin and front end scripts on 7.2 with SCRIPT_DEBUG and fix the jQuery Migrate warnings in the console now."
aliases: ["jQuery 4", "jQuery Migrate 3.6.0", "jquery-migrate warnings", "JQMIGRATE", "jquery 4 wordpress", "SCRIPT_DEBUG jquery"]
updated: 2026-12-20
---

## Why

Plugin and theme scripts that use removed jQuery APIs will break when core moves to jQuery 4. The plan from the dev note is: jQuery Migrate 3.6.0 in 7.2, the newest jQuery and jQuery UI in 7.3 if tests allow, and Migrate disabled by default at the end of 2027 (7.5 or 7.6). The dates can move. Migrate prints a console message for each use of a feature that jQuery 4 drops, so the 7.2 cycle is the time to find them. Fix the call instead of silencing the log. The work is tracked in Trac ticket 60478.

## Right

```php
<?php
// wp-config.php of a test site: unminified scripts give readable warnings.
define( 'SCRIPT_DEBUG', true );
```

## Test

Open each screen your plugin touches with the browser console open on 7.2; every `JQMIGRATE` line names the file and the deprecated call. Repeat until none come from your code.

## Applies to

Plugins and themes with jQuery code, from WordPress 7.2 onward.
