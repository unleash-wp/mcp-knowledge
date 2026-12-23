---
slug: blueprint-bundled-files-need-adjacent-access
title: "Blueprint bundle that cannot find its own files"
type: guide
status: released
wordpress: {}
source: "https://github.com/WordPress/wordpress-playground/blob/trunk/packages/docs/site/docs/blueprints/06-bundles.md"
summary: "Bundled resources need the bundle layout and, for a local directory in the CLI, the adjacent files flag; a ZIP bundle needs neither."
aliases: ["Blueprint bundle", "bundled resource", "blueprint.json zip", "File not found", "--blueprint-may-read-adjacent-files", "Blueprint ZIP", "resource bundled"]
updated: 2026-12-20
---

## Why

A bundle packs `blueprint.json` with the files it uses, such as plugin ZIPs, theme ZIPs or content files, and a step points at them with the `bundled` resource. The CLI refuses by default to let a local Blueprint read files beside it. Without the flag a reference to a bundled file fails with "File not found", although the file is there. The flag exists for safety, so grant it only for bundles you trust.

A ZIP bundle is self contained and needs no flag. `blueprint.json` belongs at the root of the ZIP. A ZIP loaded from a URL may also hold one top level folder with the file inside, which is what the macOS Compress action creates, but the CLI reads a local ZIP as it is and needs the file at the root.

## Right

```bash
cd my-bundle
zip -r ../my-bundle.zip .
cd ..
npx @wp-playground/cli@latest server --blueprint=./my-bundle.zip
npx @wp-playground/cli@latest server --blueprint=./my-bundle/ --blueprint-may-read-adjacent-files
```

## Test

Start the site from the ZIP and from the directory. Both must install the bundled plugin and show the bundled content. Remove the flag from the directory run on purpose and confirm that it fails, which proves the flag is what grants the access.

## Applies to

Blueprint bundles in the CLI. On the website the bundle must be a ZIP at a public URL with the cross-origin header, loaded with the `blueprint-url` parameter.
