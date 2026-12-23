---
slug: directory-saving-data-in-plugin-folder
title: "Plugin writes files into its own plugin folder"
type: ai-mistake
status: released
wordpress:
  min: "4.1"
source: "https://developer.wordpress.org/reference/functions/wp_upload_dir/"
summary: "A plugin update replaces the whole plugin folder, so files a plugin wrote there are lost. Write generated files and user data to the uploads folder from wp_upload_dir(), or to the database."
fix: "Take the base path from wp_upload_dir()['basedir'], make a subfolder for the plugin, and write there; keep settings in options."
aliases: ["write file plugin directory", "PluginDirectoryWrite", "WriteFile sniff", "file_put_contents plugin_dir_path", "save data in plugin folder", "wp_upload_dir basedir", "wp_tempnam", "get_temp_dir", "plugin update deletes files", "__DIR__ write", "cache files plugin folder"]
updated: 2026-12-20
---

## Why

An AI stores a log, an export or a cache file with `file_put_contents( plugin_dir_path( __FILE__ ) . 'cache.json', $data )`. When the plugin is updated, the upgrader in `class-plugin-upgrader.php` moves the old plugin folder to `upgrade-temp-backup`, installs the new files and deletes the backup when the update worked, so the file is gone.

`wp_upload_dir()` returns an array with `basedir` and `baseurl` for the uploads folder, which survives plugin updates; by default it also creates the folder. Make a subfolder for the plugin with `wp_mkdir_p()`. For short-lived files, `wp_tempnam()` and `get_temp_dir()` are the safe choices. Data that is not a file at all, such as settings, belongs in an option or a custom table.

Plugin Check reports calls that write or move files (`fwrite`, `fputs`, `file_put_contents`, `touch`, `copy`, `rename`, `copy_dir`, `move_dir`, `unzip_file`) when the target path is built from `plugin_dir_path()`, `plugins_url()`, `__FILE__`, `__DIR__`, `WP_PLUGIN_DIR`, `WP_CONTENT_DIR` outside uploads, and similar plugin constants, as an error; a target with `ABSPATH` gets a warning. A target built from `wp_upload_dir()`, `wp_tempnam()` or `get_temp_dir()` is accepted. Uploaded folders are served to the public, so files with private data still need a protection rule; see `file-path-from-request` for paths that come from a request.

## Wrong

```php
<?php
file_put_contents( plugin_dir_path( __FILE__ ) . 'cache.json', wp_json_encode( $data ) );
```

## Right

```php
<?php
$upload = wp_upload_dir();
$dir    = trailingslashit( $upload['basedir'] ) . 'acme-forms';
wp_mkdir_p( $dir );
file_put_contents( trailingslashit( $dir ) . 'cache.json', wp_json_encode( $data ) );
```

## Test

Run Plugin Check on the Wrong code: it reports writing to the plugin folder. The Right code is not reported. Update the plugin on a test site from a zip with a changed version: the Wrong `cache.json` is gone, the Right one is still in `wp-content/uploads/acme-forms`.

## Applies to

Plugins that create logs, exports, caches or generated files. The uploads folder can be moved by the site owner, which is why the path must come from the function.
