---
slug: phpstan-use-wordpress-extension-not-stub-paths
title: "Unknown WordPress functions in PHPStan"
type: guide
status: released
wordpress: {}
source: "https://github.com/WordPress/plugin-check/blob/trunk/composer.json"
summary: "PHPStan needs WordPress symbols to analyse a plugin, and the szepeviktor extension with the extension installer brings the stubs without hand written paths."
fix: "Install szepeviktor/phpstan-wordpress and phpstan/extension-installer as dev dependencies."
aliases: ["Function not found", "wordpress-stubs", "szepeviktor/phpstan-wordpress", "extension-installer", "add_action unknown", "php-stubs", "phpstan wordpress setup"]
updated: 2026-12-20
---

## Why

PHPStan does not know WordPress. Without its symbols a plugin analysis reports unknown functions and classes such as `add_action()` and `WP_Post`, and the real findings drown in noise. The Plugin Check project, maintained by the WordPress team, installs `szepeviktor/phpstan-wordpress` and `phpstan/extension-installer` as development dependencies. The extension requires the WordPress stubs package and registers WordPress aware types, and the installer loads it, so the project config needs no stub paths for core.

Hand written `scanFiles` paths into the vendor folder are fragile. They depend on the folder layout, and a missing file only shows up as a wall of errors. The extension and the stubs have to match the WordPress version you target.

## Right

```bash
composer require --dev phpstan/phpstan phpstan/extension-installer szepeviktor/phpstan-wordpress
composer exec phpstan analyse
```

## Test

Run the analysis on a file that calls core functions and confirm that no "function not found" errors remain for them. Intentionally misuse a core function signature and check that PHPStan reports it, which proves the stubs are loaded.

## Applies to

Plugin and theme repositories that run PHPStan without a full WordPress checkout. Allow the extension installer plugin in the Composer config when asked. Stubs for other plugins, such as WooCommerce, are separate packages, and classes they do not cover need their own stub file.
