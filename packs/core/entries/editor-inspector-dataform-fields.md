---
slug: editor-inspector-dataform-fields
title: "The editor inspector is built with DataForm: add, hide or change a setting as a field"
type: change
status: released
topic: extend-the-editor
wordpress:
  min: "7.2"
source: "https://make.wordpress.org/core/2026/11/24/the-editor-inspector-is-now-built-with-dataform/"
summary: "From WordPress 7.2 the post and site editor inspector draws each setting from the entity fields registry, the same fields as Quick Edit; a registered field is not shown until a view config filter lists it."
fix: "Register, update or unregister fields, list them in the view config, and move excerpt slot code into a document settings panel."
aliases: ["inspector dataform", "wp_update_entity_fields", "wp_unregister_entity_fields", "wp_get_registered_entity_fields", "get_entity_view_config_posttype_page", "post-content-info field", "PluginPostExcerpt", "__experimentalPluginPostExcerpt", "hide inspector panel", "quick edit field"]
updated: 2026-12-20
---

## Why

Plugins used to add or hide inspector rows by changing the DOM or by CSS on core panel classes. In 7.2 each setting is a field, so those hacks no longer find their markup. To add a setting, register a field on `wp_entity_fields_api_init` and a field stored in post meta needs a read and write path in a script module passed as the last argument (`getValue`, `setValue` reading `item.meta`). A registered field is available but not visible: list its id in `default_view.fields` and `form.fields` of the view config, with the filter `get_entity_view_config_{kind}_{name}` such as `get_entity_view_config_posttype_page` (added in 7.1). To remove a core row, call `wp_unregister_entity_fields( 'postType', $type, array( 'post-content-info' ) )`; to change one, `wp_update_entity_fields()` swaps chosen JavaScript parts, for example `render` or `Edit`, and keeps the label. Things that still work: `PluginDocumentSettingPanel`, `PluginPostStatusInfo`, `removeEditorPanel`, the panel switches in Preferences and the featured image filters in the post editor. The slot `wp.editPost.__experimentalPluginPostExcerpt` (deprecated since 6.6) is no longer rendered, because the excerpt is a field; move that UI into a document settings panel or a field.

## Right

```php
<?php
add_action(
	'init',
	static function () {
		wp_register_script_module( 'acme/page-fields', plugins_url( 'fields.js', __FILE__ ), array(), '1.0.0' );
	}
);

add_action(
	'wp_entity_fields_api_init',
	static function () {
		wp_register_entity_fields( 'acme', 'postType', 'page', array(
			array( 'id' => 'acme_subtitle', 'type' => 'text', 'label' => __( 'Subtitle', 'acme' ) ),
		), 'acme/page-fields' );
	}
);

add_filter(
	'get_entity_view_config_posttype_page',
	static fn( $data ) => $data->merge( array(
			'default_view' => array( 'fields' => array( 'acme_subtitle' ) ),
			'form'         => array( 'fields' => array( 'acme_subtitle' ) ),
		), 1 )
);
```

## Test

On 7.2 open a page: the Subtitle row is in the inspector and in Quick Edit. Remove the filter and the field is registered but missing from the form.

## Applies to

Plugins and themes that change editor settings on WordPress 7.2 and later.
