---
slug: wpcli-doctor-production-checks
title: "Production sites with debug and query logging left on"
type: guide
status: released
wordpress: {}
source: "https://make.wordpress.org/cli/handbook/guides/doctor/doctor-default-checks/"
summary: "wp doctor runs quick checks for autoload size and for debug constants, but it needs check names or the all flag to run anything."
aliases: ["wp doctor", "doctor-command", "SAVEQUERIES production", "WP_DEBUG production", "autoload-options-size", "Doctor Checks", "production check"]
updated: 2026-12-20
---

## Why

Debug settings that help in development cost speed and leak information in production. `SAVEQUERIES` stores a backtrace for every SQL query, which is expensive, and `WP_DEBUG` can print notices to visitors. The `wp doctor` package bundles checks for these constants and for the autoloaded options size, where the default check warns above 900 kb. Core's Site Health uses a different limit of 800000 bytes, so the two tools can disagree about the same site.

The command does nothing without arguments. It needs one or more check names or the `--all` flag, and it exits with code 1 when a check reports the status error, while a warning alone leaves the exit code at 0. The package is optional and must be installed first. The `--all` option adds a checksum request to the network and file scans over all of `wp-content`, so it is too heavy as a default on production.

## Right

```bash
wp package install wp-cli/doctor-command
wp doctor list
wp doctor check autoload-options-size constant-savequeries-falsy constant-wp-debug-falsy
# staging only: wp doctor check --all --spotlight
```

## Test

Run the named checks on a site where `SAVEQUERIES` is defined as true and confirm that the check is reported with a status other than success, and read the exit code too, because a warning does not change it. Fix the constant and confirm that the check reports success. Running the command with neither names nor `--all` should print an error, not a pass.

## Applies to

Staging and production sites with WP-CLI. Installing the package changes the server, so on production do it only after agreement. A failed check is a prompt to look, not proof of a fault, because some hosts set constants on purpose.
