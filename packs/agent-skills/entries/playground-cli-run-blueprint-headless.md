---
slug: playground-cli-run-blueprint-headless
title: "Checking a Blueprint or building a site snapshot without a browser"
type: guide
status: released
wordpress: {}
source: "https://github.com/WordPress/wordpress-playground/blob/trunk/packages/docs/site/docs/developers/05-local-development/04-wp-playground-cli.md"
summary: "Playground CLI can run a Blueprint without a web server or build a site ZIP from one, which suits CI checks and repro cases."
aliases: ["run-blueprint", "build-snapshot", "test blueprint", "headless", "CI Playground", "--blueprint-may-read-adjacent-files", "Snapshot", "local blueprint bundle"]
updated: 2026-12-20
---

## Why

A Blueprint that has never been run is a guess. Errors such as a wrong property, a missing file or a failing step appear only when the steps execute. The CLI offers `run-blueprint`, which executes a Blueprint file without starting a web server and so fits a CI job, and `build-snapshot`, which writes a ZIP of the resulting site for sharing as a reproduction.

A local Blueprint directory that references bundled files is blocked from reading them unless the `--blueprint-may-read-adjacent-files` flag is given, as a safety measure. A ZIP bundle contains everything and needs no flag. Use the flag only for Blueprints you trust, because it lets the Blueprint read files beside it.

## Right

```bash
npx @wp-playground/cli@latest run-blueprint --blueprint=./blueprint.json
npx @wp-playground/cli@latest run-blueprint --blueprint=./my-bundle/ --blueprint-may-read-adjacent-files
npx @wp-playground/cli@latest build-snapshot --blueprint=./blueprint.json --outfile=./site.zip
```

## Test

Check the exit code of the run in CI and read the step number in any error, which counts the compiled steps after shorthands were expanded. For a snapshot, open the ZIP in a fresh Playground and confirm the expected plugins, options and pages, and rerun with `--verbosity=debug` if something is missing.

## Applies to

Blueprint development and automated checks with Playground CLI. A successful run proves that the steps executed, not that the plugin behaves correctly, so add a check of the visible result.
