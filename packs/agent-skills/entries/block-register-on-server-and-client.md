---
slug: block-register-on-server-and-client
title: "Block registered only in JavaScript"
type: guide
status: released
wordpress:
  min: "5.8"
source: "https://developer.wordpress.org/block-editor/getting-started/fundamentals/registration-of-a-block/"
summary: "Register every block on the server from its block.json as well as in JavaScript, because dynamic rendering, block supports, block hooks and theme.json styles need the PHP registration."
fix: "Call register_block_type() with the block folder on init and keep registerBlockType() for the client settings."
aliases: ["register_block_type", "register block.json", "block PHP registration", "register_block_type_from_metadata", "block registration", "blocks-manifest"]
updated: 2026-12-20
---

## Why

A block known only to JavaScript works in the editor but misses everything WordPress does on the server. Dynamic rendering, block supports, block hooks, style variations and styling through theme.json all depend on the block type being registered in PHP, so a theme.json rule for such a block is ignored. With block.json as the single source, PHP reads the metadata and JavaScript registers only the client settings under the same name. Since WordPress 7.0 a block that only renders on the server can skip JavaScript entirely with `supports.autoRegister` and a `render_callback`. Since WordPress 6.8 `wp_register_block_types_from_metadata_collection()` registers a whole build folder from the generated manifest in one call, which saves reading each file.

## Right

```php
<?php
add_action( 'init', function () {
	register_block_type( __DIR__ . '/build/notice' );
} );

// 6.8 and later, many blocks at once:
// wp_register_block_types_from_metadata_collection( __DIR__ . '/build', __DIR__ . '/build/blocks-manifest.php' );
```

## Test

Call `WP_Block_Type_Registry::get_instance()->is_registered( 'acme/notice' )` on a front end request and expect true. Add a rule for the block in theme.json and confirm it reaches the output. In the editor, JavaScript must register the same name with `registerBlockType()` and only the `edit` and `save` settings.

## Applies to

Plugins and themes that ship blocks. Point the path at the build folder where block.json is copied. Register on `init`, in the main plugin file or a loader that runs on every request.
