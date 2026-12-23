---
slug: playground-cli-database-lost-with-plugin-mount
title: "Playground CLI server loses the database when only a plugin is mounted"
type: guide
status: released
wordpress: {}
source: "https://github.com/WordPress/wordpress-playground/blob/trunk/packages/docs/site/docs/developers/05-local-development/04-wp-playground-cli.md"
summary: "With server mode and only a plugin or theme mounted, the SQLite database lives in a temp folder, so mount wp-content before installation to keep it."
aliases: ["--mount-before-install", "--mount", "playground sqlite", "database lost", "wp-content/database", "auto-mount", "keep Playground data"]
updated: 2026-12-20
---

## Why

Server mode stores WordPress and the SQLite database in a temp folder named after the process. When only a plugin or theme is auto-mounted, the database is inside that folder and is lost when the server stops, together with posts, settings and test data. Auto-mounting a full WordPress folder keeps the database under `wp-content/database/` of that project. Auto-mounting a `wp-content` folder keeps it only if a `database` folder already exists there. Temp sites older than two days that no process uses are cleaned up automatically.

The documented fix is to mount `wp-content` before the installation, so the installer writes the database into the project.

## Wrong

```bash
npx @wp-playground/cli@latest server --auto-mount
```

## Right

```bash
cd my-wordpress-project
npx @wp-playground/cli@latest server --mount-before-install=./wp-content:/wordpress/wp-content
```

## Test

Create a post, stop the server and start it again with the same command. The post must still exist and the project must contain `wp-content/database/`. Add that folder to the ignore file of the repository so the database is not committed.

## Applies to

Playground CLI server mode. The `start` command stores the site itself and does not need this mount. On Windows use the directory based mount options if the colon format fails.
