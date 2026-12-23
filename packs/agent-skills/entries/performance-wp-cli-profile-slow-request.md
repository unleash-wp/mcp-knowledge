---
slug: performance-wp-cli-profile-slow-request
title: "Optimising before finding where the request spends its time"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/cli/commands/profile/stage/"
summary: "wp profile splits a request into stages and hooks, so measure first and tune only the stage or callback that dominates."
aliases: ["wp profile", "profile-command", "wp profile stage", "wp profile hook", "profile request", "slow hooks", "slow hook", "bootstrap main_query template", "slow query", "slow site", "slow database", "database queries"]
updated: 2026-12-20
---

## Why

Guessing at the cause of a slow page leads to caches and rewrites that change nothing. `wp profile` loads WordPress, runs a request and reports time per part. The stage command splits the request into bootstrap, main query and template, where bootstrap covers loading plugins and the theme and firing `init`. The hook command lists the callbacks on a hook with their time and query count, and `--spotlight` hides rows with near zero values. The command comes from a WP-CLI package, so it is not there until the package is installed.

Isolating a cause by skipping plugins or the theme changes behaviour and can hide the problem, so treat that result as a clue and confirm it with a normal run.

## Right

```bash
wp package install wp-cli/profile-command
wp profile stage --spotlight --url=https://example.test/slow-page/
wp profile hook init --spotlight --url=https://example.test/slow-page/
```

## Test

Run the same stage command before and after a fix against the same URL and compare the stage that dominated. If the numbers do not move, the target URL, the caches or the opcode cache differ between the runs, so make them equal before drawing a conclusion.

## Applies to

Local and staging sites where WP-CLI is available. On production, ask first: profiling runs real requests and the package install changes the server.
