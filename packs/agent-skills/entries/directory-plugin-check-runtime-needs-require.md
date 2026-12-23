---
slug: directory-plugin-check-runtime-needs-require
title: "Plugin Check run that only covers static checks"
type: guide
status: released
wordpress: {}
source: "https://github.com/WordPress/plugin-check/blob/trunk/README.md"
summary: "The wp plugin check command runs only static checks by default, and runtime checks need the plugin active on a test site and cli.php loaded with --require."
aliases: ["wp plugin check", "Plugin Check", "plugin-check cli.php", "runtime checks", "static checks", "PCP", "--require", "Plugin Review"]
updated: 2026-12-20
---

## Why

A clean result from `wp plugin check` can mean less than it seems. The README of Plugin Check says that by default WP-CLI runs static checks only, and that including runtime checks needs a workaround: load `cli.php` from the Plugin Check folder with `--require` before WordPress loads. Runtime checks run parts of the code, for example hooks with the plugin active, so use them on a local test site and never on production. A run that skipped the runtime checks must be reported as static only.

The command takes a plugin slug, a path or a URL of a ZIP. Plugin Check itself has to be installed and active on the test site first, since it provides the `plugin check` command.

## Right

```bash
wp plugin is-active plugin-check
wp plugin check my-plugin --format=json
wp plugin check my-plugin --require=./wp-content/plugins/plugin-check/cli.php
```

## Test

Run both forms and compare the findings. Keep errors and warnings visible and do not add ignore flags only to get a green result. After a fix, rerun the same command so that the results are comparable, and record which checks ran.

## Applies to

Local development and test sites for plugins that will be published on WordPress.org. Findings are best practice results and not an approval by the review team; guideline questions still need a manual read.
