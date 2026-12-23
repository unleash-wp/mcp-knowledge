---
slug: playground-cli-xdebug
title: "Debugging PHP in Playground CLI with Xdebug"
type: guide
status: released
wordpress: {}
source: "https://github.com/WordPress/wordpress-playground/blob/trunk/packages/docs/site/docs/developers/07-xdebug/02-getting-started.md"
summary: "Start the CLI server with the xdebug flag to debug mounted plugin code, and back up IDE settings before using the automatic IDE integration."
aliases: ["Playground Xdebug", "--xdebug", "--experimental-unsafe-ide-integration", "Breakpoints", "VS Code launch.json", "PhpStorm", "debug Playground"]
updated: 2026-12-20
---

## Why

Breakpoints in a Playground site need Xdebug in its PHP runtime and path mappings between the mounted folder and the files in the editor. The server command accepts `--xdebug`, and the CLI prints the WordPress address once it is up. An experimental flag can write the IDE configuration for VS Code or PhpStorm, including path mappings. It edits the IDE's own files, which is why it carries `unsafe` in its name, so keep a copy of those files first. The integration works only with PHP versions below 8.5 and cannot be combined with the experimental devtools.

If breakpoints are not hit, the usual reasons are that the IDE is not listening, breakpoints are disabled in the IDE, or the mapping points at the wrong folder.

## Right

```bash
cd my-plugin
npx @wp-playground/cli@latest server --xdebug --auto-mount
npx @wp-playground/cli@latest server --xdebug --experimental-unsafe-ide-integration=vscode --auto-mount
```

## Test

Set a breakpoint in a hook callback of the mounted plugin, start the debug listener, and load the page that runs it. Execution must stop at the breakpoint with the file path of your project. Stop the server with Ctrl+C and disconnect the debugger before starting another run.

## Applies to

Local plugin and theme debugging with Playground CLI. Inspect the generated launch configuration after using the IDE flag, and remove it if it is not wanted in the repository.
