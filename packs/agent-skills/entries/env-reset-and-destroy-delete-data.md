---
slug: env-reset-and-destroy-delete-data
title: "Resetting or destroying a wp-env site that holds work"
type: guide
status: released
wordpress: {}
source: "https://github.com/WordPress/gutenberg/blob/trunk/packages/env/README.md"
summary: "wp-env reset and destroy permanently delete the posts, media and settings of the local site, so export what you need first."
fix: "Export the database and copy uploads you need before reset or destroy, and avoid the force flag when unsure."
aliases: ["wp-env reset", "wp-env destroy", "wp-env cleanup", "reset database", "--force", "delete local site", "wp-env clean"]
updated: 2026-12-20
---

## Why

Resetting the database, cleaning up and destroying are common fixes for a broken local site, and all three remove data. `reset` restores the databases of the chosen environment, and the README warns that it permanently deletes posts, pages and media. `cleanup` removes containers, volumes, networks and local files but keeps images. `destroy` also removes the images and deletes the local files. The `cleanup` and `destroy` commands take `--force` to skip the confirmation prompt. Lifecycle scripts configured for the project run after each command unless `--no-scripts` is passed, so a reset can also trigger setup commands.

The site is only a development copy, but test content, imported data and hand made settings take time to rebuild.

## Right

```bash
wp-env status
wp-env run cli --env-cwd=wp-content/plugins/my-plugin wp db export backup.sql
wp-env reset development
wp-env start
```

## Test

Check that the backup file exists in the mapped project folder before running the reset. After the restart, import the file again if the old content is needed and confirm the site loads. Read the status output first so the command acts on the environment you mean.

## Applies to

Docker based wp-env runs. The export command writes into the plugin folder because that folder is mapped to the host; adjust the folder to a mapped path of your project. Add the dump to the ignore file of the project, because it contains user data, and never put it in a folder that a web server publishes. The `reset` command takes `all`, `development` or `tests`.
