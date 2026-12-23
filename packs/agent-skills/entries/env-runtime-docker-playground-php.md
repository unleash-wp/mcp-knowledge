---
slug: env-runtime-docker-playground-php
title: "Choosing the wp-env runtime"
type: guide
status: released
wordpress: {}
source: "https://github.com/WordPress/gutenberg/blob/trunk/packages/env/README.md"
summary: "wp-env runs on Docker by default, and its Playground and PHP runtimes are experimental, use SQLite and lack run, so pick the runtime by the features the test needs."
aliases: ["--runtime=playground", "--runtime=php", "wp-env without Docker", "wp-env SQLite", "wp-env run missing", "wp-env MariaDB", "Docker Alternative", "wp-env runtime"]
updated: 2026-12-20
---

## Why

Two experimental runtimes avoid Docker, and they do not offer everything the default does. The README comparison lists these differences. The Docker runtime has MySQL compatible databases, `wp-env run`, Xdebug, SPX profiling, multisite, custom PHP versions and a configurable MariaDB version. The Playground runtime uses SQLite, supports Xdebug, phpMyAdmin, multisite and custom PHP versions, but lacks `wp-env run` and `wp-env logs`. The PHP runtime uses the PHP installed on the computer with SQLite and supports neither Xdebug, multisite nor a custom PHP version.

A test that depends on MySQL behaviour, on a command run in a container, or on multisite gives a wrong answer on a runtime without it. The runtime is chosen when the environment is first started, and later commands detect it until the environment is destroyed.

## Right

```json
{
  "runtime": "playground",
  "plugins": [ "." ]
}
```

## Test

Run a smoke test that reads the database type, for example through the Site Health info screen, and confirm that it matches what the production setup uses. Rerun the suite on the Docker runtime before relying on results from an experimental one. The `--runtime` flag overrides the setting in the file.

## Applies to

wp-env projects. When a `.wp-env.json` exists it replaces auto detection, so list the project explicitly with `.` in `plugins` or `themes`. Choose Docker when the work needs MySQL, commands in containers or profiling.
