---
slug: directory-plugin-header-fields
title: "Plugin header comment with wrong or missing fields for the plugin directory"
type: ai-mistake
status: released
wordpress:
  min: "5.8"
source: "https://developer.wordpress.org/plugins/plugin-basics/header-requirements/"
summary: "The header in the main plugin file needs a Plugin Name; the directory also expects Description, Version, License and the version requirements. Plugin URI must be your own, and the text domain must match the slug."
fix: "Fill Description, Version, Requires at least, Requires PHP, License and Text Domain; use your own Plugin URI, a lowercase slug as text domain, and a Domain Path that starts with a slash."
aliases: ["plugin header", "plugin_header_invalid", "Plugin URI wordpress.org", "Requires at least header", "Requires PHP header", "License header", "Text Domain header", "Domain Path header", "Update URI", "Requires Plugins header", "Plugin Check header fields", "plugin name header", "header description length"]
updated: 2026-12-20
---

## Why

Only `Plugin Name` is required for WordPress to treat a file as a plugin. The directory and Plugin Check ask for more, and an AI often leaves fields out or fills them wrongly. Fields in the handbook:

- `Plugin URI`: a unique address of your own. A wordpress.org address is not allowed there.
- `Description`: short, under 140 characters.
- `Version`: compared with PHP `version_compare()`, so `1.02` is greater than `1.1`.
- `Requires at least` and `Requires PHP`: the lowest versions the plugin works on. Core reads them since 5.3.
- `License` and `License URI`: the short licence name, such as GPL v2 or later, and a link to its text.
- `Text Domain`: the slug of the plugin, lowercase with dashes and no underscores or spaces. `Domain Path` is the folder with the translations and starts with a slash, like `/languages`.
- `Update URI` (since 5.8) stops an update from the directory with the same name from overwriting a plugin that updates itself. `Requires Plugins` (since 6.5) lists the slugs of required plugins, separated by commas, and not the file path.
- `Network` can only be `true`; leave it out otherwise.

The readme file repeats some of these values and has to agree with them; see `directory-stable-tag-matches-plugin-version` and `directory-gpl-compatible-licence-and-assets`. The text domain must also match every translation call; see `i18n-function-missing-text-domain`.

## Wrong

```php
<?php
/*
 * Plugin Name: Acme Forms
 * Plugin URI:  https://wordpress.org/plugins/acme-forms/
 * Text Domain: Acme_Forms
 * Domain Path: languages
 */
```

## Right

```php
<?php
/*
 * Plugin Name:       Acme Forms
 * Plugin URI:        https://example.com/acme-forms/
 * Description:       Simple contact forms for your site.
 * Version:           1.0.0
 * Requires at least: 6.2
 * Requires PHP:      7.4
 * Author:            Acme
 * License:           GPL v2 or later
 * License URI:       https://www.gnu.org/licenses/gpl-2.0.html
 * Text Domain:       acme-forms
 * Domain Path:       /languages
 */
```

## Test

Run Plugin Check on the Wrong header: it reports the missing description, version and licence, the directory address in Plugin URI, and the text domain and domain path. The Right header gives no header message when the plugin folder is named `acme-forms` and a `languages` folder exists next to the main file. Call `get_plugin_data()` on the file and check that `RequiresWP`, `RequiresPHP`, `TextDomain` and `DomainPath` hold the values.

## Applies to

The main plugin file of every plugin. A single comment block is enough; the file may also hold a file DocBlock before it.
