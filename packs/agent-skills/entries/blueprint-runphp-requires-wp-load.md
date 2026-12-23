---
slug: blueprint-runphp-requires-wp-load
title: "runPHP step that calls WordPress functions without loading WordPress"
type: ai-mistake
status: released
wordpress: {}
source: "https://github.com/WordPress/wordpress-playground/blob/trunk/packages/docs/site/static/handbook/blueprints-steps.md"
summary: "A runPHP step starts without WordPress loaded, so code that uses WordPress functions must begin by requiring wp-load.php."
fix: "Start the code with a require_once of /wordpress/wp-load.php."
aliases: ["runPHP", "wp-load.php", "Call to undefined function", "Blueprint PHP", "writeFile mu-plugin", "run code in blueprint", "runPHPWithOptions"]
updated: 2026-12-20
---

## Why

The `runPHP` step executes a PHP snippet in the Playground runtime, but WordPress is not loaded for it. Calling `update_option()`, `wp_insert_post()` or any other function fails with an undefined function error, and the Blueprint stops at that step. The handbook says the code has to load `wp-load.php` first. The same holds for `runPHPWithOptions`.

Code in a must-use plugin written with a `writeFile` step is different: it runs inside WordPress on every request, so it needs no `require` and loads without an activation step.

## Wrong

```json
{
  "step": "runPHP",
  "code": "<?php update_option( 'blogname', 'Demo' );"
}
```

## Right

```json
{
  "step": "runPHP",
  "code": "<?php require_once '/wordpress/wp-load.php'; update_option( 'blogname', 'Demo' );"
}
```

## Test

Run the Blueprint and read the option back in the admin or with a second `runPHP` step that writes it to a file. The error log of the run must not contain an undefined function message. For plain options, the `siteOptions` shorthand needs no PHP at all.

## Applies to

Blueprint steps that run PHP in Playground, in the browser and in the CLI. Prefer the shorthands and dedicated steps when they exist, and keep PHP snippets short.
