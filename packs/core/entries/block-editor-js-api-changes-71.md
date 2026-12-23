---
slug: block-editor-js-api-changes-71
title: "Block editor JS changes in 7.1: variation transforms, html innerContent, template part editing, entity records"
type: change
status: released
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/08/04/miscellaneous-block-editor-changes-in-wordpress-7-1/"
summary: "7.1 adds variationName to block transforms, innerContent for core/html variations and the setting disableContentOnlyForTemplateParts; getEntityRecords returns full lists for unpaginated entities; two experimental block functions are stabilized."
fix: "Use the stable function names, drop per_page -1 workarounds only after testing, and set the editor setting through block_editor_settings_all."
aliases: ["variationName transform", "switchToBlockType third argument", "__experimentalCloneSanitizedBlock", "__experimentalSanitizeBlockAttributes", "cloneSanitizedBlock", "innerContent variation core/html", "disableContentOnlyForTemplateParts", "getEntityRecords per_page", "supportsPagination", "@wordpress/nux", "@wordpress/reusable-blocks", "marked showdown pasteHandler"]
updated: 2026-12-20
---

## Why

Several smaller editor APIs changed in 7.1.

- A transform in `transforms.to` may set `variationName`, and `switchToBlockType( blocks, name, variationName )` takes the variation as third argument. The transform then applies only to that variation of the target block.
- `registerBlockVariation( 'core/html', ... )` accepts `innerContent`, an array of static HTML strings where each `null` marks the place of the next entry of `innerBlocks`. The inner blocks are editable and locked in place; the rest is inert. It works only for `core/html`, and Custom HTML now accepts blocks nested in its markup.
- The editor setting `disableContentOnlyForTemplateParts` restores normal editing of template parts. Set it in PHP with `block_editor_settings_all`, or with `updateSettings` on the `core/block-editor` store. In template-locked mode content-only editing stays off.
- `getEntityRecords()` sliced every entity to the default `per_page` of 10 on the client. That was a bug. Only entities that declare `supportsPagination: true` are sliced now; the others return all records, so lists that were truncated before can grow. `per_page: -1` is harmless but no longer needed.
- `__experimentalCloneSanitizedBlock` and `__experimentalSanitizeBlockAttributes` still work and log a deprecation. Use `cloneSanitizedBlock` and `sanitizeBlockAttributes`.
- `@wordpress/nux` is a no-op package; use `Guide` from `@wordpress/components`. The APIs of `@wordpress/reusable-blocks` log deprecations; read synced patterns with the normal entity functions.
- Pasted Markdown is parsed with `marked` instead of `showdown`, which follows CommonMark.

## Right

```php
<?php
add_filter(
	'block_editor_settings_all',
	static function ( $settings ) {
		$settings['disableContentOnlyForTemplateParts'] = true;
		return $settings;
	}
);
```

## Test

Open a template part in the editor on 7.1 with the filter: its blocks edit normally instead of content only. Call `wp.blocks.cloneSanitizedBlock` and check that the console shows no deprecation, then call the experimental name and check that it does.

## Applies to

Block, plugin and theme developers on WordPress 7.1 and later. The setting and `innerContent` do not exist before 7.1.
