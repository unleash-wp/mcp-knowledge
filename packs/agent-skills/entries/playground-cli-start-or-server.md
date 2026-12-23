---
slug: playground-cli-start-or-server
title: "Choosing between start and server in Playground CLI"
type: guide
status: released
wordpress: {}
source: "https://github.com/WordPress/wordpress-playground/blob/trunk/packages/docs/site/docs/developers/05-local-development/04-wp-playground-cli.md"
summary: "Playground CLI start keeps the site between runs and mounts the current project, while server is a throwaway site with manual control."
aliases: ["wp-playground cli", "playground start", "playground server", "--reset", "wp-now", "local Playground", "start --reset"]
updated: 2026-12-20
---

## Why

The two commands behave differently and a wrong choice costs hours. `start` detects a plugin, theme or WordPress folder, mounts it, logs in as admin, opens a browser and stores the site under a folder in the home directory, keyed by the working directory. `server` keeps its site in an operating system temp folder that is removed once the server stops, and everything is explicit: mounts, login, install mode. It suits CI and scripted setups.

The `--reset` flag works only with `start`. It deletes the stored site and starts clean. With `server` there is nothing to reset, and a site you mounted at `/wordpress` has to be deleted or restored by hand. Playground uses SQLite, so behaviour that depends on MySQL needs another environment.

## Right

```bash
cd my-plugin
npx @wp-playground/cli@latest start
npx @wp-playground/cli@latest start --reset
npx @wp-playground/cli@latest server --wp=6.8 --php=8.4 --auto-mount
```

## Test

Install a marker option from the admin, stop the CLI and start it again with the same command. With `start` the option must still be there and disappear after `--reset`; with `server` it must be gone. Check the Node.js version listed in the CLI requirements before the first run, since the minimum has changed between releases.

## Applies to

Local plugin and theme work with Playground CLI. Pin `--wp` and `--php` when reproducing a bug, because the defaults move. Playground sites are disposable test sites, so use no production data in them.
