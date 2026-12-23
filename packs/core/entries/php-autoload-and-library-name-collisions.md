---
slug: php-autoload-and-library-name-collisions
title: "Bundled PHP libraries and Composer packages collide with the copy of another plugin"
type: ai-mistake
status: released
wordpress: {}
source: "https://developer.wordpress.org/plugins/plugin-basics/best-practices/"
summary: "Every plugin shares one PHP process, so a library copy such as a Composer package can be declared twice, which ends in a fatal error."
fix: "Prefix functions, classes, constants and globals with a unique slug, put the code in your own namespace, and prefix or scope the bundled libraries."
aliases: ["Cannot declare class already in use", "plugin conflict composer", "composer vendor conflict plugin", "php-scoper strauss", "function_exists wrapper"]
updated: 2026-12-20
---

## Why

All active plugins and the theme run in the same PHP process. When two of them declare `function helper()`, or both ship `Parsedown` or a Guzzle version through Composer, the second declaration is a fatal error ("Cannot redeclare function") or the first loaded copy wins and the other plugin breaks on a method it expects. Wrapping a declaration in `function_exists()` or `class_exists()` hides the fatal error, but then your code runs with the other plugin's version. The WordPress plugin handbook asks for a unique prefix on everything global. For bundled libraries, rename the namespace of the package when you build the plugin, with a tool such as Strauss or PHP-Scoper, so your copy cannot be mixed up with another.

## Wrong

```php
<?php
function get_settings() {
	return get_option( 'settings' );
}
require_once __DIR__ . '/vendor/autoload.php'; // Brings Guzzle, unscoped.
```

## Right

```php
<?php
namespace Acme\Plugin;

function get_settings() {
	return get_option( 'acme_settings' );
}
require_once __DIR__ . '/vendor-prefixed/autoload.php'; // Libraries renamed to Acme\Vendor.
```

## Test

Activate your plugin next to one that bundles the same library. The wrong setup fatals or uses the other copy; the right one loads cleanly. `php -r 'function a(){} function a(){}'` shows the redeclare fatal.

## Applies to

Plugins and themes that declare global functions, classes or options, and those that ship Composer packages.
