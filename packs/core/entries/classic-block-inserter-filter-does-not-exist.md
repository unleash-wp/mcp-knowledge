---
slug: classic-block-inserter-filter-does-not-exist
title: "wp_classic_block_supports_inserter does not exist: the Classic block stays in the inserter"
type: ai-mistake
status: released
topic: extend-the-editor
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/07/07/the-classic-block-stays-in-the-inserter-for-wordpress-7-1/"
summary: "A planned 7.1 change to hide the Classic block (core/freeform) and a filter called wp_classic_block_supports_inserter were reverted before release; the filter is not in any WordPress version and the block stays in the inserter."
fix: "Do nothing to keep the Classic block; to hide it for new content, filter allowed_block_types_all and leave core/freeform out of the list."
aliases: ["wp_classic_block_supports_inserter", "hide classic block", "core/freeform inserter", "Enable Classic Block plugin", "classic block hidden 7.1", "disable classic block", "remove classic block from inserter"]
updated: 2026-12-20
---

## Why

An early 7.1 dev note announced that the Classic block would disappear from the inserter, with the filter `wp_classic_block_supports_inserter` to bring it back. That note is still online with a banner that the change was reverted. The later note says the block remains in the inserter with unchanged behavior, the filter was removed before any stable release, and the deprecation notice and the "Enable Classic Block" plugin plan are gone. Code that adds this filter does nothing: no error, no effect. Text that promises the Classic block is hidden in 7.1 or 7.2 is wrong.

If a site really wants to stop new Classic blocks, the supported tool is the list of allowed block types. Existing `core/freeform` content keeps working, and the Classic editor of post types without block editor support is a different thing. Limiting the list removes every block not named. The example builds it from the blocks registered in PHP, so a block that is registered only in JavaScript is not in that list and disappears from the editor; if a site has such blocks, add their names to the list or unregister the Classic block with `wp.blocks.unregisterBlockType( 'core/freeform' )` in an editor script instead.

## Wrong

```php
<?php
// Has no effect, the hook is never applied.
add_filter( 'wp_classic_block_supports_inserter', '__return_false' );
```

## Right

```php
<?php
add_filter(
	'allowed_block_types_all',
	static function ( $allowed_block_types, $context ) {
		if ( 'core/edit-post' !== $context->name ) {
			return $allowed_block_types;
		}
		if ( true === $allowed_block_types ) {
			$allowed_block_types = array_keys( WP_Block_Type_Registry::get_instance()->get_all_registered() );
		}
		return is_array( $allowed_block_types ) ? array_values( array_diff( $allowed_block_types, array( 'core/freeform' ) ) ) : $allowed_block_types;
	},
	10,
	2
);
```

## Test

Open the inserter on 7.1 with the wrong code: the Classic block is listed. With the right code it is gone, and a post that already contains a Classic block still opens.

## Applies to

Sites and plugins on WordPress 7.1 and later. Check blocks that only a script registers before using the allow-list. The filter name appears in reverted dev notes and in text written from them.
