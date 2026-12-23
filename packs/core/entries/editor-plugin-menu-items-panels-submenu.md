---
slug: editor-plugin-menu-items-panels-submenu
title: "Editor Options menu: plugin items move to Panels, the as prop is ignored"
type: change
status: released
topic: extend-the-editor
wordpress:
  min: "7.2"
source: "https://make.wordpress.org/core/2026/11/11/editor-the-options-and-view-menus-now-use-the-new-menu-component/"
summary: "In 7.2 the Options and View menus of the editor use the Menu component of @wordpress/ui; PluginMoreMenuItem, PluginSidebarMoreMenuItem and PluginPreviewMenuItem ignore the as prop, and plugin items sit in a Panels submenu."
fix: "Remove the as prop and use icon, onClick, href, disabled and children; in e2e tests select by role and name after opening Options and then Panels."
aliases: ["PluginMoreMenuItem as prop", "PluginSidebarMoreMenuItem", "PluginPreviewMenuItem", "components-menu-item__button", "editor Options menu plugin", "Panels submenu", "menuitemcheckbox", "ActionItem as"]
updated: 2026-12-20
---

## Why

The editor menus no longer use the `MenuItem` of `@wordpress/components`. The `as` prop was never documented; it only worked because extra props reached `ActionItem`. Since 7.2 the three plugin menu items ignore it and log a deprecation warning, because the editor must render the item inside its own menu, and a menu item bundled in your plugin has its own React context and cannot join it. Pass the label as children and use `icon`, `onClick`, `href` and `disabled`; `PluginSidebarMoreMenuItem` takes `target`. Items of plugins now live in a Panels submenu, not a separate Plugins group. The markup changed, so CSS or tests that target `.components-menu-item__button` match nothing. Direct users of `ActionItem` from `@wordpress/interface` can still pass `as` if the component forwards its props and ref to a DOM element.

## Right

```js
import { PluginMoreMenuItem } from '@wordpress/editor';
import { external } from '@wordpress/icons';

<PluginMoreMenuItem icon={ external } onClick={ openTool }>
	Open my tool
</PluginMoreMenuItem>;

// In an e2e test, open Options first.
await page.getByRole( 'menuitem', { name: 'Panels', exact: true } ).click();
await page.getByRole( 'menuitemcheckbox', { name: 'Open my tool', exact: true } ).click();
```

## Test

On 7.2 open Options, then Panels: the item is there. With `as` set, the browser console shows the deprecation warning and the default item is drawn.

## Applies to

Plugins that add editor menu items and tests that open the Options menu, on WordPress 7.2 and later.
