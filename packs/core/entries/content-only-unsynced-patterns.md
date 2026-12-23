---
slug: content-only-unsynced-patterns
title: "Unsynced patterns and template parts open in contentOnly mode by default"
type: change
status: released
topic: patterns
wordpress:
  min: "7.0"
source: "https://make.wordpress.org/core/2026/03/15/pattern-editing-in-wordpress-7-0/"
summary: "In WordPress 7.0 unsynced patterns and template parts default to contentOnly editing; blocks need an attribute with role content or supports.contentRole to stay editable, and disableContentOnlyForUnsyncedPatterns opts out."
fix: "Mark content attributes with role content (or supports.contentRole), add supports.listView for container blocks, and test patterns in contentOnly mode."
aliases: ["contentOnly", "contentRole", "supports listView", "disableContentOnlyForUnsyncedPatterns", "content only pattern", "unsynced pattern editing", "pattern editing mode", "block hidden in list view", "edit pattern spotlight"]
updated: 2026-12-20
---

## Why

Before 7.0 the inner blocks of an unsynced pattern were fully editable. Now they open in contentOnly mode: people change text and media, not structure. An unsynced pattern is edited fully through the Edit pattern button or a double click, which enters a spotlight mode. Synced patterns and template parts open an isolated editor through Edit original.

In contentOnly mode a block is editable only if it has an attribute with `"role": "content"`. A block without one is hidden in List View and cannot be selected. When no attribute fits, `supports.contentRole: true` has the same effect, but the attribute role is preferred. If a parent and a child block both have a content role, such as list and list item, children can be inserted. A new `supports.listView: true` adds a List View tab to the inspector so people can reorder and add inner blocks, which suits container blocks.

Pattern authors should check that every part a person is meant to change stays reachable, and limit insertion with `allowedBlocks` where needed. A site can opt out of the new default for unsynced patterns with the editor setting `disableContentOnlyForUnsyncedPatterns`. Then blocks with `patternName` metadata are no longer section blocks. Template parts and synced patterns ignore the setting.

## Right

```php
<?php
add_filter(
	'block_editor_settings_all',
	function ( $settings ) {
		$settings['disableContentOnlyForUnsyncedPatterns'] = true;
		return $settings;
	}
);
```

## Test

Insert an unsynced pattern with a custom block on 7.0: the block must stay visible in List View and its content must be editable. Remove the `role` from its content attribute and check that it disappears. With the filter above the pattern's inner blocks are fully editable again.

## Applies to

Block authors, pattern authors and plugins that add toolbar or sidebar controls to pattern editing, on WordPress 7.0 and later.
