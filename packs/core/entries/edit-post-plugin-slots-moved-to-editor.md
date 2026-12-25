---
slug: edit-post-plugin-slots-moved-to-editor
title: "Editor plugin panels imported from @wordpress/edit-post"
type: change
status: released
wordpress:
  min: "6.6"
source: "https://developer.wordpress.org/block-editor/reference-guides/packages/packages-editor/"
summary: "PluginSidebar, PluginDocumentSettingPanel and the other plugin slots moved from @wordpress/edit-post to @wordpress/editor in WordPress 6.6; the old exports warn and render nothing in the site editor."
fix: "Import the plugin slots from @wordpress/editor and register them with registerPlugin()."
aliases: ["PluginSidebar", "PluginDocumentSettingPanel", "wp.editPost.PluginSidebar", "editor plugin sidebar", "PluginPostStatusInfo", "Plugin Panel Site Editor", "edit-post deprecated"]
signals:
  - match: '\bPlugin(?:BlockSettingsMenuItem|DocumentSettingPanel|MoreMenuItem|PrePublishPanel|PostPublishPanel|PostStatusInfo|Sidebar|SidebarMoreMenuItem)\b[^;]{0,200}from\s+[''"]@wordpress/edit-post[''"]'
    class: context
    language: js
    condition: "the name is imported as an editor plugin slot, not a component of the same name defined in the project"
  - match: '\bwp\.editPost\.Plugin(?:BlockSettingsMenuItem|DocumentSettingPanel|MoreMenuItem|PrePublishPanel|PostPublishPanel|PostStatusInfo|Sidebar|SidebarMoreMenuItem)\b'
    class: context
    language: js
    condition: "the code is an editor script that uses the global wp.editPost"
  - match: '\{[^{}]{0,200}?\bPlugin(?:BlockSettingsMenuItem|DocumentSettingPanel|MoreMenuItem|PrePublishPanel|PostPublishPanel|PostStatusInfo|Sidebar|SidebarMoreMenuItem)\b[^{}]{0,200}\}\s*=\s*(?:window\.)?wp\.editPost\b'
    class: context
    language: js
    condition: "the code is an editor script that uses the global wp.editPost"
updated: 2026-12-24
---

## Why

Since WordPress 6.6 the plugin slots live in `@wordpress/editor`, which the post editor and the site editor both use. The same names are still exported from `@wordpress/edit-post`, but each one logs a deprecation warning and passes the call on to the new component. In the site editor the old export renders nothing at all, so a panel that works in the post editor is missing there without any error. The eight affected slots are `PluginBlockSettingsMenuItem`, `PluginDocumentSettingPanel`, `PluginMoreMenuItem`, `PluginPrePublishPanel`, `PluginPostPublishPanel`, `PluginPostStatusInfo`, `PluginSidebar` and `PluginSidebarMoreMenuItem`. In scripts without a build step the same change is `wp.editPost.X` to `wp.editor.X`.

## Wrong

```js
import { registerPlugin } from '@wordpress/plugins';
import { PluginDocumentSettingPanel } from '@wordpress/edit-post';

registerPlugin( 'acme-panel', {
	render: () => <PluginDocumentSettingPanel name="acme-panel" title="Acme" />,
} );
```

## Right

```js
import { registerPlugin } from '@wordpress/plugins';
import { PluginDocumentSettingPanel } from '@wordpress/editor';

registerPlugin( 'acme-panel', {
	render: () => <PluginDocumentSettingPanel name="acme-panel" title="Acme" />,
} );
```

## Test

Open the editor with the console visible. The console must not name `wp.editPost.PluginDocumentSettingPanel`. Then open the same plugin in the site editor and check that the panel appears there too.

## Applies to

Editor scripts of plugins that add sidebars, document panels, menu items or publish panels. The post editor keeps working with the old import, so check the site editor as well.
