---
slug: blueprint-git-directory-needs-reftype
title: "git:directory resource with a branch name but no refType"
type: guide
status: released
wordpress: {}
source: "https://github.com/WordPress/wordpress-playground/blob/trunk/packages/docs/site/docs/blueprints/04-resources.md"
summary: "A git:directory resource resolves only HEAD reliably, so a branch or tag name needs refType, and GitHub source should use this resource, not a branch ZIP URL."
aliases: ["git:directory", "refType", "Blueprint GitHub", "installPlugin git", "branch install", "targetFolderName", "plugin from GitHub", "git resource"]
updated: 2026-12-20
---

## Why

A `git:directory` resource fetches a folder of a repository at a given reference. Without `refType`, only `HEAD` resolves reliably, so a branch or tag name is not found and the step fails. The accepted types include branch, tag and commit. The schema also lists `refname` for full reference names. The folder name on disk is derived from the repository URL, path and reference, so a plugin should set `options.targetFolderName` to a stable name.

For source code, prefer this resource to a `url` resource that points at a generated branch ZIP or a repository page, since those often return HTML, need a login, or lack the cross-origin header. Use `url` for built release ZIP files.

## Wrong

```json
{
  "step": "installPlugin",
  "pluginData": {
    "resource": "git:directory",
    "url": "https://github.com/WordPress/block-development-examples",
    "ref": "trunk"
  }
}
```

## Right

```json
{
  "step": "installPlugin",
  "pluginData": {
    "resource": "git:directory",
    "url": "https://github.com/WordPress/block-development-examples",
    "ref": "trunk",
    "refType": "branch",
    "path": "plugins/data-basics-59c8f8"
  },
  "options": { "activate": true, "targetFolderName": "data-basics" }
}
```

## Test

Run the Blueprint and open the plugin list. The plugin must be listed under the chosen folder name and be active. A branch name that does not exist or a private repository shows up as a fetch error in the first step.

## Applies to

Blueprint steps that accept a directory reference, such as `installPlugin` and `installTheme`, for public repositories on GitHub and GitLab. Pin a commit in shared demos so the result does not change when the branch moves.
