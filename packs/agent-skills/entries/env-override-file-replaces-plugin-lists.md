---
slug: env-override-file-replaces-plugin-lists
title: "wp-env override file that replaces the plugin list"
type: guide
status: released
wordpress: {}
source: "https://github.com/WordPress/gutenberg/blob/trunk/packages/env/README.md"
summary: "In .wp-env.override.json only config and mappings are merged with the base file, so a plugins or themes list there replaces the whole list."
aliases: [".wp-env.override.json", "wp-env override", "wp-env plugins missing", "wp-env config merge", "--config override", "local wp-env settings"]
updated: 2026-12-20
---

## Why

Developers put personal settings in `.wp-env.override.json` so they stay out of version control. The README states that the override takes precedence over `.wp-env.json`, and that only `config` and `mappings` are merged. Every other field, including `plugins` and `themes`, is replaced as a whole. An override that adds one extra plugin therefore removes the project itself and the other plugins from the environment, and the site starts without them.

With a custom config file given through `--config`, the override file name is derived by inserting `.override` before the extension, so `staging.json` reads `staging.override.json`.

## Wrong

```json
{
  "plugins": ["WordPress/classic-editor"]
}
```

## Right

```json
{
  "plugins": [
    ".",
    "WordPress/classic-editor"
  ],
  "config": { "WP_DEBUG_LOG": true }
}
```

## Test

Start the environment and open the plugin list. The project plugin and every plugin from the base file must still be active next to the added one. Check that the added `config` constants are set and the base constants are still present.

## Applies to

wp-env projects with a base configuration and local overrides. Add the override file to the repository ignore file. Changes to the configuration apply at the next start.
