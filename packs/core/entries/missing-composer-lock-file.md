---
slug: missing-composer-lock-file
title: "Release built without a committed composer.lock"
type: guide
status: released
wordpress:
  min: "5.0"
source: "https://getcomposer.org/doc/01-basic-usage.md#commit-your-composer-lock-file-to-version-control"
summary: "Commit composer.lock and let release builds install from it, so every build ships the exact dependency versions you tested."
fix: "Commit composer.lock, remove it from .gitignore and let the release script install from it instead of updating."
aliases: ["composer.lock missing", "lock dependencies", "reproducible build", "vendor folder", "Lockfile"]
signals:
  - match: '\bcomposer\s+update\b'
    class: context
    language: php
    condition: "Does the script build or deploy a release instead of upgrading dependencies on purpose?"
updated: 2026-12-20
---

## Why

`composer.json` holds version ranges such as `^2.0`. Without a committed `composer.lock`, the install step resolves those ranges again on every run, so a build next month can ship newer dependency code than the one that was tested. The lock file pins exact versions, and Composer states that committing it makes everyone who sets up the project, including CI and production, use the same versions. The Composer documentation also recommends it for libraries, for the library's own tests. When another project requires the library, Composer ignores the library's lock file. Release scripts should use the install command, which follows the lock file, and keep the update command for deliberate upgrades.

## Wrong

```php
<?php
passthru( 'composer update --no-dev --optimize-autoloader', $code );
exit( $code );
```

## Right

```php
<?php
if ( ! is_file( __DIR__ . '/composer.lock' ) ) {
	fwrite( STDERR, "composer.lock is missing\n" );
	exit( 1 );
}
passthru( 'composer install --no-dev --optimize-autoloader', $code );
exit( $code );
```

## Test

Build the release twice, a week apart or on two machines, and compare the version of every package in the vendor folder. The two lists must be identical. Check that the repository tracks `composer.lock` and that `.gitignore` does not list it.

## Applies to

Plugins and themes that ship a `vendor` folder, and any project built with Composer. Dependencies are raised on purpose with an update, and the changed lock file is committed with the change.
