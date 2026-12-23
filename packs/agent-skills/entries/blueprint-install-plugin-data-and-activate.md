---
slug: blueprint-install-plugin-data-and-activate
title: "installPlugin step with the old zip property or a misplaced activate"
type: ai-mistake
status: released
wordpress: {}
source: "https://github.com/WordPress/wordpress-playground/blob/trunk/packages/docs/site/docs/blueprints/03-data-format.md"
summary: "An installPlugin step takes its source in pluginData and its activation in options.activate, and the WordPress.org resource needs a separate slug."
fix: "Use pluginData for the source, put activate inside options, and give a wordpress.org resource a slug property."
aliases: ["installPlugin", "pluginZipFile", "pluginData", "Blueprint activate", "InvalidBlueprintError", "Unexpected property activate", "installTheme themeData"]
updated: 2026-12-20
---

## Why

The Blueprint schema rejects unknown properties, so a step with the wrong shape fails validation before anything is installed. Older examples use `pluginZipFile` and `themeZipFile`, which are deprecated in favour of `pluginData` and `themeData`. The `activate` flag belongs inside `options`, not next to the step or inside the data, and a resource such as `wordpress.org/plugins` takes the plugin name in a separate `slug` property, not appended to the resource string. No extra activation step is needed after an install that sets `options.activate`; a separate `activatePlugin` step is for plugins already on disk.

## Wrong

```json
{
  "step": "installPlugin",
  "pluginZipFile": { "resource": "wordpress.org/plugins/woocommerce" },
  "activate": true
}
```

## Right

```json
{
  "step": "installPlugin",
  "pluginData": { "resource": "wordpress.org/plugins", "slug": "woocommerce" },
  "options": { "activate": true }
}
```

## Test

Paste the Blueprint into the Blueprint editor of Playground or run it with the CLI. Validation must pass, and the plugin list in the admin must show the plugin as active. A path such as `/steps/2/pluginData` in an error message points at the step to correct.

## Applies to

Blueprint version 1 files for Playground, in the browser, the CLI and bundles. The same shape applies to `installTheme` with `themeData`. Blueprint version 2 uses a different declaration format.
