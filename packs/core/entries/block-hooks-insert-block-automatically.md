---
slug: block-hooks-insert-block-automatically
title: "Inserting a block next to another block with Block Hooks instead of editing content"
type: guide
status: released
wordpress:
  min: "6.4"
source: "https://developer.wordpress.org/block-editor/reference-guides/block-api/block-registration/"
summary: "A block can ask to be inserted before, after, as first child or as last child of another block with blockHooks in block.json; the hooked_block_types and hooked_block filters change or cancel the insertion from PHP."
fix: "Declare blockHooks in block.json, or filter hooked_block_types; use hooked_block_{name} to set attributes or return null to skip."
aliases: ["blockHooks", "block hooks", "hooked_block_types", "hooked_block filter", "insert block automatically", "firstChild lastChild", "auto insert block theme", "ignoredHookedBlocks", "get_hooked_blocks"]
updated: 2026-12-20
---

## Why

A plugin that wants its block in every template, after the post title or at the end of the navigation, used to edit template files or content strings. Block Hooks (WordPress 6.4) let the block say where it belongs. In `block.json`, `blockHooks` maps an anchor block name to a position: `before`, `after`, `firstChild` or `lastChild`. A block cannot hook itself; core reports `_doing_it_wrong` and ignores it. Core adds the block to block templates, template parts and patterns that contain the anchor, when they load in the editor and on the front end. Insertion is not forced: a user who removes the hooked block in the editor keeps it removed, because core records the block in the anchor's `ignoredHookedBlocks` metadata. A block that does not allow multiple instances (`supports.multiple` false) is not hooked again when the content already has it. For control from PHP, the filter `hooked_block_types` (6.4) gets the list of block names for an anchor, a position and the context, so a plugin can add or remove names; `hooked_block` and `hooked_block_{block name}` (6.5) get the parsed block, so a callback can set attributes, add inner blocks, or return `null` to skip the insertion. The anchor and position arrive as arguments, so one callback can check both.

## Right

```json
{
	"apiVersion": 3,
	"name": "acme/share-buttons",
	"title": "Share buttons",
	"category": "widgets",
	"blockHooks": {
		"core/post-content": "after"
	}
}
```

## Test

Open a block theme's single post template in the site editor: the block appears after the post content without any edit by the site owner. Remove it there and reload: it stays removed.

## Applies to

Plugins and themes on WordPress 6.4 and later; the `hooked_block` filters need 6.5. Registration from PHP takes the same data in the `block_hooks` argument.
