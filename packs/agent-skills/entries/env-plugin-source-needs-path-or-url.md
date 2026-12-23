---
slug: env-plugin-source-needs-path-or-url
title: "wp-env plugin entry that is a WordPress.org slug"
type: guide
status: released
wordpress: {}
source: "https://github.com/WordPress/gutenberg/blob/trunk/packages/env/README.md"
summary: "wp-env sources must be a path, a GitHub reference, an SSH repository or a ZIP URL, so a bare plugin slug is rejected as an unrecognized source."
fix: "Use the downloads.wordpress.org ZIP URL, a GitHub owner and repo, or a local path."
aliases: ["wp-env plugins slug", "Invalid or unrecognized source", "wp-env akismet", "downloads.wordpress.org zip", "wp-env GitHub source", "wp-env themes", "wp-env mappings"]
updated: 2026-12-20
---

## Why

The `core`, `plugins`, `themes` and `mappings` fields take a source string. The README lists these forms: a relative or absolute path, a GitHub repository as `owner/repo` with an optional path and `#ref`, an SSH repository, and a URL that ends in `.zip`, such as the download link of a WordPress.org plugin. A WordPress.org slug such as `akismet` matches none of them. wp-env stops with an error saying the source is invalid or unrecognized, and the environment does not start.

Remote sources are downloaded into a temporary folder under `~/.wp-env`, and `wp-env start --update` downloads fresh copies. Without a branch a GitHub source uses the default branch of the repository.

## Wrong

```json
{
  "plugins": [ ".", "akismet" ]
}
```

## Right

```json
{
  "plugins": [
    ".",
    "WordPress/classic-editor#trunk",
    "../shared/my-addon"
  ]
}
```

## Test

Run the start command and read its output for source errors. After it finishes, the plugin list in the admin must show every entry, and the project path must show the plugin from your working directory.

## Applies to

`.wp-env.json` for plugin and theme development. Plugins that are not on WordPress.org are listed by path or repository in the same way.
