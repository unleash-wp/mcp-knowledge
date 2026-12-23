---
slug: bundled-library-never-updated
title: "Outdated libraries bundled in a plugin or theme"
type: security
status: released
topic: untrusted-input
wordpress: {}
source: "https://developer.wordpress.org/plugins/plugin-basics/best-practices/"
summary: "A plugin that ships its own copy of a PHP or JavaScript library keeps that copy's known flaws until someone updates it. Track what you bundle, run composer audit and npm audit before each release, and update or remove what is flagged."
fix: "Keep a lock file, run composer audit and npm audit in the release steps, update flagged packages, and ship only the files the plugin runs."
aliases: ["composer audit", "npm audit", "outdated library plugin", "vulnerable dependency", "vendor folder in plugin", "bundled jquery plugin", "dependency update plugin", "known vulnerabilities library", "supply chain wordpress plugin", "php-scoper vendor prefix"]
updated: 2026-12-20
---

## Why

The code in `vendor/` and `node_modules` is part of your product when you ship it. A flaw that is published for an old version of a library, an image parser, an HTTP client or a PDF writer, works against your users until you release an update, and attackers look for installed versions. Core is the same: several of the releases listed in this pack updated bundled libraries. Keep `composer.lock` and `package-lock.json` in the repository so that builds are the same each time. Run `composer audit` and `npm audit` as a step of every release, and read the result before the tag. Ship only what the plugin runs, because tests and demo files in a package are extra attack surface. If two plugins load different versions of a library, prefix the namespace of your copy with a tool such as PHP-Scoper.

## Wrong

```bash
# release script
composer install --no-dev
zip -r plugin.zip .
```

## Right

```bash
# release script
composer install --no-dev --no-interaction
composer audit --locked || exit 1
npm ci && npm audit --omit=dev --audit-level=high || exit 1
# dist-archive is a separate WP-CLI package: wp package install wp-cli/dist-archive-command
wp dist-archive . plugin.zip
```

## Test

Pin an old version of a package with a published advisory in the lock file. The wrong script builds the zip anyway. The right script stops with a non-zero exit code and names the advisory.

## Applies to

Plugins and themes with `vendor/` or `node_modules` content in the package. For the lock file see the entry on a missing composer lock file. OWASP Top 10: vulnerable and outdated components, software supply chain failures.
