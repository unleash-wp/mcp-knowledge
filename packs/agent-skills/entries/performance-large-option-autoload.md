---
slug: performance-large-option-autoload
title: "Large option values loaded on every request"
type: guide
status: released
wordpress:
  min: "6.6"
source: "https://developer.wordpress.org/reference/functions/add_option/"
summary: "Options that are autoloaded are read into memory on every request, so large or rarely used values belong in options saved with autoload set to false."
fix: "Save big or rarely read data with the autoload argument set to false, and measure the autoloaded total."
aliases: ["autoload bloat", "alloptions", "large wp_options", "autoload options", "slow options", "autoload false", "Site Health autoload", "slow query", "slow site", "slow database", "plugin options", "store options"]
updated: 2026-12-20
---

## Why

Every request loads all autoloaded options in one query, and a large total slows every page, the admin and REST alike. Since WordPress 6.6 an option saved without an explicit value is autoloaded unless the value is larger than 150000 bytes, a limit that `wp_max_autoloaded_option_size` can change. Site Health reports a critical status once the autoloaded total reaches 800000 bytes, and `site_status_autoloaded_options_size_limit` changes that limit. Options used on a few screens, caches, logs and imported data gain nothing from autoloading.

For an option that already exists, `update_option()` changes the autoload value only when the value changes in the same call. Passing the string `'no'` still works but has been deprecated since 6.7; use a boolean.

## Wrong

```php
<?php
// Default autoload: a long list is read on every request.
update_option( 'acme_import_log', $entries );
```

## Right

```php
<?php
// Read only on the plugin screen, so keep it out of the autoload set.
update_option( 'acme_import_log', $entries, false );
```

## Test

Read the autoloaded total before and after the change with `wp option list`, using its `--autoload=on` filter and the `total_bytes` output format, and confirm that the option is gone from the largest entries (the `size_bytes` field sorts them). The Site Health screen shows the same total as a status.

## Applies to

Plugins and themes that store data with `add_option()` or `update_option()`, WordPress 6.6 and later for the default size limit and Site Health check. The autoload argument itself exists in older versions.
