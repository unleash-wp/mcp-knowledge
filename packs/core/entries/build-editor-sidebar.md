---
slug: build-editor-sidebar
title: "How to add a PluginSidebar to the editor"
type: guide
status: released
wordpress:
  min: "6.6"
source: "https://developer.wordpress.org/block-editor/reference-guides/slotfills/plugin-sidebar/"
summary: "Register a plugin with registerPlugin() whose render function returns PluginSidebar and PluginSidebarMoreMenuItem imported from @wordpress/editor, and read and write post meta with useEntityProp()."
fix: "Import PluginSidebar from @wordpress/editor, expose the meta to the editor in PHP, and edit it through useEntityProp( 'postType', postType, 'meta' )."
aliases: ["PluginSidebar", "PluginSidebarMoreMenuItem", "SlotFill", "registerPlugin", "PluginDocumentSettingPanel", "post meta sidebar"]
updated: 2026-12-20
---

## Why

The editor is built from slots, and a fill puts a component into one of them. `PluginSidebar` fills the slot for an own sidebar with an icon in the top toolbar, and `PluginSidebarMoreMenuItem` is meant to add a menu entry for it (`target` must equal the sidebar's `name`). Both come from `@wordpress/editor` since 6.6, so they also work in the site editor. The old home `@wordpress/edit-post` is deprecated. `registerPlugin()` from `@wordpress/plugins` mounts the `render` component inside the editor. A smaller panel in the document tab is `PluginDocumentSettingPanel`, which needs no icon. For a slot of your own, `createSlotFill()` from `@wordpress/components` gives a `Slot` and a `Fill` pair. A sidebar is a place for values that belong to the post. Store them as post meta registered in PHP, as in the first lines of the code, with `show_in_rest`, a type, `single`, a sanitize callback and an `auth_callback` that checks `edit_post`. Without `show_in_rest`, or when the post type lacks `custom-fields` support, the value silently never reaches the editor. In the editor `useEntityProp( 'postType', type, 'meta' )` returns the meta object and a setter, and the normal Save button writes it. The `icon` can be a Dashicons name, so no icon package is needed. Do not use `edit-post` or `wp.editPost`.

## Right

```js
// PHP, on init: register_post_meta( 'post', 'acme_subtitle', array( 'type' => 'string', 'single' => true,
//   'show_in_rest' => true, 'sanitize_callback' => 'sanitize_text_field',
//   'auth_callback' => function ( $allowed, $key, $post_id ) { return current_user_can( 'edit_post', $post_id ); } ) );
import { registerPlugin } from '@wordpress/plugins';
import { PluginSidebar, PluginSidebarMoreMenuItem, store as editorStore } from '@wordpress/editor';
import { useEntityProp } from '@wordpress/core-data';
import { PanelBody, TextControl } from '@wordpress/components';
import { useSelect } from '@wordpress/data';
import { __ } from '@wordpress/i18n';

function AcmeSidebar() {
	const postType = useSelect( ( select ) => select( editorStore ).getCurrentPostType(), [] );
	const [ meta, setMeta ] = useEntityProp( 'postType', postType, 'meta' );

	return (
		<>
			<PluginSidebarMoreMenuItem target="acme-sidebar">
				{ __( 'Acme settings', 'acme' ) }
			</PluginSidebarMoreMenuItem>
			<PluginSidebar name="acme-sidebar" title={ __( 'Acme settings', 'acme' ) } icon="admin-generic">
				<PanelBody>
					<TextControl
						label={ __( 'Subtitle', 'acme' ) }
						value={ meta?.acme_subtitle ?? '' }
						onChange={ ( acme_subtitle ) => setMeta( { ...meta, acme_subtitle } ) }
					/>
				</PanelBody>
			</PluginSidebar>
		</>
	);
}

registerPlugin( 'acme-sidebar', { render: AcmeSidebar } );
```

## Test

Open a post: the icon must appear in the top toolbar. Open Options, then the Panels submenu: the entry for `PluginSidebarMoreMenuItem` is listed there, not in the top level of the menu. Open the sidebar, type a subtitle and use the Save button, then reload: the value must come back. Check `get_post_meta()` for the key. Open the site editor with the console visible: no deprecation notice about `edit-post` may appear.

## Applies to

Plugins that add post level settings in the block editor. The script needs the `wp-plugins`, `wp-editor`, `wp-core-data`, `wp-components` and `wp-data` handles, which the build's asset file lists. Meta for other post types needs its own call for each type.
