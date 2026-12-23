---
slug: allowed-block-types-all-by-context
title: "Limiting editor blocks with allowed_block_types instead of allowed_block_types_all"
type: ai-mistake
status: released
wordpress:
  min: "5.8"
source: "https://developer.wordpress.org/reference/hooks/allowed_block_types_all/"
summary: "The filters allowed_block_types and block_categories are deprecated since 5.8; allowed_block_types_all and block_categories_all run for every editor, so a list returned without checking the context also removes blocks in the site editor and widgets."
fix: "Use allowed_block_types_all( $allowed, $context ) and block_categories_all( $categories, $context ), and look at $context->name and $context->post before you return a list."
aliases: ["allowed_block_types", "allowed_block_types_all", "block_categories", "block_categories_all", "disable blocks", "restrict blocks per post type", "WP_Block_Editor_Context", "unregister blocks editor", "limit blocks in editor"]
updated: 2026-12-20
---

## Why

Both old filters pass the post as the second argument and were deprecated in 5.8, because the block editor now also runs in the site editor, the widgets screen and the customizer, where there is no post. The new filters get a `WP_Block_Editor_Context`: `name` is `core/edit-post` (the default), `core/edit-site`, `core/edit-widgets` or `core/customize-widgets`, and `post` is set when a post is being edited. The default value is `true` for all registered blocks; returning an array limits the editor to those names, and returning `false` removes every block. A callback that returns a list for every call therefore also limits the site editor and the widgets screen, so templates lose the blocks they are built from. The filter changes what the inserter offers, not what the server accepts: blocks already in content still render, and REST requests can still save any markup, so it is a way to curate the editor, not a security rule. For categories, return the full array from `block_categories_all` and add or reorder entries.

## Wrong

```php
<?php
add_filter(
	'allowed_block_types',
	static function ( $allowed, $post ) {
		return array( 'core/paragraph', 'core/heading' );
	},
	10,
	2
);
```

## Right

```php
<?php
add_filter(
	'allowed_block_types_all',
	static function ( $allowed, $context ) {
		if ( 'core/edit-post' === $context->name && ! empty( $context->post ) && 'post' === $context->post->post_type ) {
			return array( 'core/paragraph', 'core/heading' );
		}
		return $allowed;
	},
	10,
	2
);
```

## Test

Open a post, a page and the site editor. The right version limits the inserter to the two blocks only in posts. The wrong version runs only where a post is edited and logs a deprecation notice; a version of the new filter that skips the context check would also limit pages and the site editor.

## Applies to

Plugins and themes on WordPress 5.8 and later that curate the inserter. Block locking and `templateLock` are separate and control what can be changed inside a block, not which blocks exist.
