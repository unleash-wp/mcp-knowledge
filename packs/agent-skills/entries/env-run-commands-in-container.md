---
slug: env-run-commands-in-container
title: "Running commands in wp-env from the wrong folder or with swallowed flags"
type: guide
status: released
wordpress: {}
source: "https://github.com/WordPress/gutenberg/blob/trunk/packages/env/README.md"
summary: "wp-env run starts in the WordPress root of the container, so use --env-cwd for plugin tools and a double dash to pass flags that wp-env would take itself."
aliases: ["wp-env run cli", "--env-cwd", "wp-env phpunit", "wp-env composer", "wp-env run php --help", "wp-env WP-CLI", "command in container", "wp-env double dash"]
updated: 2026-12-20
---

## Why

The working directory of `wp-env run` is the root of the WordPress install in the container, not the plugin folder. Composer and PHPUnit started there look for `composer.json` and `vendor` in the wrong place. The `--env-cwd` option sets the directory, and a path without a leading slash is relative to the WordPress root.

Options that wp-env knows are parsed by wp-env first. Running `php --help` in the container shows the help of wp-env instead, because the flag is taken as its own. A double dash ends wp-env option parsing and passes everything after it to the container. The same applies to package scripts, where an extra double dash is needed so that flags reach wp-env. The `cli` container has WP-CLI, Composer and PHPUnit, and it shares the database and mapped folders with the `wordpress` container.

## Right

```bash
wp-env run cli wp plugin list
wp-env run cli --env-cwd=wp-content/plugins/my-plugin composer install
wp-env run cli --env-cwd=wp-content/plugins/my-plugin vendor/bin/phpunit
wp-env run cli php -- --version
```

## Test

Run the Composer command and confirm that `vendor` appears in the plugin folder on the host. Run the PHP version command with and without the double dash and confirm that only the second one prints the PHP version.

## Applies to

Docker based wp-env environments. The Playground and PHP runtimes have no `wp-env run`. Long commands are worth wrapping in package scripts for the team.
