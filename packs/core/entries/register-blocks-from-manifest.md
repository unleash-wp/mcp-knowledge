---
slug: register-blocks-from-manifest
title: "Registering many blocks with a blocks manifest instead of a loop over files"
type: guide
status: released
wordpress:
  min: "6.8"
source: "https://developer.wordpress.org/reference/functions/wp_register_block_types_from_metadata_collection/"
summary: "wp-scripts can write blocks-manifest.php; wp_register_block_types_from_metadata_collection() (6.8) registers every block of the folder from it, and wp_register_block_metadata_collection() (6.7) only registers the manifest so the metadata is not read file by file."
fix: "Build with wp-scripts build --blocks-manifest and call wp_register_block_types_from_metadata_collection( $build, $manifest ) on init; keep a register_block_type() loop for older versions."
aliases: ["wp_register_block_types_from_metadata_collection", "wp_register_block_metadata_collection", "blocks-manifest.php", "register many blocks", "multi block plugin", "glob block.json register_block_type", "WP_Block_Metadata_Registry", "wp-scripts blocks-manifest"]
updated: 2026-12-20
---

## Why

A plugin with ten blocks often loops over `glob( __DIR__ . '/build/*/block.json' )` and calls `register_block_type()` for each file, so WordPress reads and decodes ten JSON files on every request. WordPress 6.7 added `wp_register_block_metadata_collection( $path, $manifest )`: the manifest is one PHP file with the metadata of all blocks, which core reads once. WordPress 6.8 added `wp_register_block_types_from_metadata_collection( $path, $manifest )`, which registers the collection (when you pass the manifest) and then registers each block of it with `register_block_type_from_metadata()`. If the collection is already registered, call it with the path alone. `@wordpress/scripts` writes the manifest when you build with `--blocks-manifest`, to `blocks-manifest.php` in the output folder by default. Both functions must run on `init`, like any block registration. On 6.7, register the collection and keep the loop; before 6.7 keep the loop alone, so guard the new calls with `function_exists()`. Rebuild after each `block.json` change, because the manifest is a copy: a stale manifest registers the old metadata.

## Right

```php
<?php
add_action(
	'init',
	static function () {
		$build = __DIR__ . '/build';
		if ( function_exists( 'wp_register_block_types_from_metadata_collection' ) ) {
			wp_register_block_types_from_metadata_collection( $build, $build . '/blocks-manifest.php' );
			return;
		}
		foreach ( glob( $build . '/*/block.json' ) as $file ) {
			register_block_type( $file );
		}
	}
);
```

## Test

Run `npx wp-scripts build --blocks-manifest`, activate the plugin on 6.8 or later and call `WP_Block_Type_Registry::get_instance()->is_registered( 'acme/one' )` for each block name: all are registered. Change a block title in `block.json` without rebuilding and the old title stays.

## Applies to

Plugins and themes that ship several blocks, on WordPress 6.8 and later; 6.7 has only the collection function. A single block can keep `register_block_type()`.
