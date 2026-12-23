---
slug: navigation-block-child-font-size-not-propagated
title: "Navigation block no longer copies its font size to child items in 7.1"
type: change
status: released
topic: create-blocks
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/08/04/miscellaneous-block-editor-changes-in-wordpress-7-1/"
summary: "In WordPress 7.1 core/navigation-link, core/navigation-submenu, core/home-link and core/page-list no longer get the font size classes or styles of the parent Navigation block, so themes that target has-*-font-size on menu items lose that rule."
fix: "Style the items by inheritance from the Navigation block, or add the classes back with a render_block filter."
aliases: ["navigation font size", "has-large-font-size navigation-link", "render_block_core/navigation-link", "navigation submenu font size em", "core/page-list font size", "wp-block-navigation-item font-size", "nested menu font size compounding"]
updated: 2026-12-20
---

## Why

Until 7.0 the Navigation block copied its `fontSize` or custom font size onto every child item. With relative units such as `em`, nested submenus multiplied the size (1.5em, then 2.25em, then 3.375em), and the editor and front end could disagree. In 7.1 the children no longer receive the class or style, and text size comes from normal CSS inheritance. A theme that targets `.wp-block-navigation-item.has-large-font-size`, or reads a `style="font-size"` on the `li`, now finds nothing. Visual output is usually the same or better; check menus with submenus and any custom font size on single items.

The old result can be restored per block with `render_block_{$name}` filters that read `$block->context` (`fontSize` and `style.typography.fontSize`) and add the class or a font-size declaration to the first `li` (the `ul` for the page list) with `WP_HTML_Tag_Processor`. Prefer fixing the CSS; the filter adds the markup the change removed.

## Right

```css
/* Inherit from the Navigation block instead of matching has-*-font-size on items. */
.wp-block-navigation .wp-block-navigation-item {
	font-size: inherit;
}
```

## Test

Set a large font size on a Navigation block with a submenu on 7.1. The items follow the size once, without growing at each level. The markup of an item has no `has-large-font-size` class any more.

## Applies to

Block themes and plugins with custom navigation CSS on WordPress 7.1 and later.
