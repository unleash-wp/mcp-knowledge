---
slug: blueprint-top-level-properties-shape
title: "Invented or misplaced top level Blueprint properties"
type: ai-mistake
status: released
wordpress: {}
source: "https://github.com/WordPress/wordpress-playground/blob/trunk/packages/docs/site/docs/blueprints/03-data-format.md"
summary: "A version 1 Blueprint rejects unknown keys, so debug constants go in constants, plugins in plugins, and preferredVersions holds only php and wp."
fix: "Move debug flags to constants, plugin installs to plugins or installPlugin steps, and keep features to networking and intl."
aliases: ["features.debug", "preferredVersions plugins", "InvalidBlueprintError", "Blueprint schema", "WP_DEBUG Blueprint", "Unexpected property", "blueprint-schema.json", "validate blueprint"]
updated: 2026-12-20
---

## Why

The Blueprint schema allows only documented keys, and validation fails on anything else before a step runs. Generated Blueprints often invent a `debug` key under `features`, put `plugins` inside `preferredVersions`, or give a patch version such as `8.3.1`. The `features` object accepts only `networking` and `intl`. The `preferredVersions` object takes `php` and `wp`, and the data format guide asks for both when it is present. PHP versions have no patch number. Debug flags are WordPress constants and belong in `constants`, which expands to a `defineWpConfigConsts` step.

Set the `$schema` property to the published schema file so an editor reports these errors while typing.

## Wrong

```json
{
  "preferredVersions": { "php": "8.3.1", "plugins": ["gutenberg"] },
  "features": { "debug": true }
}
```

## Right

```json
{
  "preferredVersions": { "php": "8.3", "wp": "latest" },
  "features": { "networking": true },
  "constants": { "WP_DEBUG": true, "WP_DEBUG_DISPLAY": true },
  "plugins": ["gutenberg"]
}
```

## Test

Validate the file in the Blueprint editor or in an editor that reads the schema. The error output names the offending path, such as `/preferredVersions`. Then run the Blueprint and confirm that the constants are defined and the plugin is installed.

## Applies to

Blueprint version 1 files. Version 2 uses a different declaration with its own keys, so check the `version` field before applying this advice.
