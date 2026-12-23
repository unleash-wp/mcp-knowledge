---
slug: directory-gpl-compatible-licence-and-assets
title: "Directory plugin with a non GPL licence on code, libraries or assets"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/"
summary: "Everything in a WordPress.org plugin, including libraries, images and data, must be under the GPL or a GPL compatible licence, and the licence declared in the plugin header and the readme with the same value."
fix: "Declare GPL-2.0-or-later in the header and replace libraries or assets under incompatible terms."
aliases: ["Guideline 1", "GPL", "license header", "License URI", "GPL compatible", "Apache 2.0", "ionCube", "plugin license"]
updated: 2026-12-20
---

## Why

Guideline 1 requires that all code, data and images stored in the plugin directory comply with the GPL or a compatible licence, and recommends the same licence as WordPress, GPLv2 or later. Included third party libraries and images must be compatible too, and the GNU project keeps the list of compatible licences. The plugin header has `License` and `License URI` fields, with GPLv2 or later as the documented example. The URI field links to the licence text on gnu.org.

Licence terms that restrict use, such as non commercial clauses, are not compatible. Apache 2.0 is compatible with GPL version 3 but not with GPL version 2 only, which matters for a plugin declared as GPLv2 only. Guideline 4 also forbids obfuscated code, so encoded PHP is out as well.

## Right

```php
<?php
/**
 * Plugin Name:       Acme Export
 * License:           GPL-2.0-or-later
 */
```

## Test

List every bundled library and asset with its licence, and compare each with the GNU list of compatible licences. Check that the main file carries the header and that the licence text or reference ships in the package. Unclear terms need a decision before submission, not after a rejection.

## Applies to

Plugins submitted to WordPress.org. Premium add-ons hosted elsewhere follow their own terms, but anything uploaded to the directory has to meet guideline 1.
