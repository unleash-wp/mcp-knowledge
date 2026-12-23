---
slug: site-editor-view-config-filters
title: "Changing Site Editor list screens with get_entity_view_config_posttype_* filters"
type: change
status: released
topic: extend-the-editor
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/07/31/filtering-site-editor-screens-in-wordpress-7-1/"
summary: "Since WordPress 7.1 the DataViews and DataForm setup of the Pages, Templates, Template Parts and Patterns screens comes from get_entity_view_config_posttype_{page|wp_template|wp_template_part|wp_block}, which hand a WP_View_Config_Data object to a callback."
fix: "Hook the filter, change default_view, default_layouts, view_list or form with merge(), replace(), set() or remove() and a schema version of 1, and return the object."
aliases: ["get_entity_view_config_posttype_page", "get_entity_view_config_posttype_wp_template", "WP_View_Config_Data", "wp_get_entity_view_config_hook_name", "default_view default_layouts view_list", "site editor pages list default layout", "quick edit form fields site editor", "DataViews default view php", "view config api"]
updated: 2026-12-20
---

## Why

The Site Editor lists pages, templates, template parts and patterns with DataViews and edits them in a DataForm. Before 7.1 a plugin had no server-side way to change the default layout, sort order, visible fields or Quick Edit form. Now each screen reads a configuration built by a filter named `get_entity_view_config_{kind}_{name}`, all lowercase: `get_entity_view_config_posttype_page`, `..._wp_template`, `..._wp_template_part` and `..._wp_block` for patterns. 7.2 also provides `attachment` and `root_site`. Core hooks its own defaults at priority 5, so a callback at the default priority 10 sits on top.

The callback receives a `WP_View_Config_Data` object, not an array, and must return it; other keys the callback invents are discarded. Four keys exist: `default_view`, `default_layouts`, `view_list` (the sidebar entries such as All or Drafts) and `form`. Every write method takes a patch and the schema version it was written for, now `1`; an unknown version is refused with a notice. `merge()` merges key by key and lists by `id`, `slug` or `field`. `replace()` is `merge()` but swaps whole lists. `set()` swaps the whole value of each named key. `remove()` deletes by name. A top-level `null` resets a key to its default.

## Right

```php
<?php
add_filter(
	'get_entity_view_config_posttype_page',
	static function ( $data ) {
		return $data->merge(
			array(
				'default_view' => array(
					'type' => 'grid',
					'sort' => array(
						'field'     => 'title',
						'direction' => 'asc',
					),
				),
			),
			1
		);
	}
);
```

## Test

Open Pages in the Site Editor on 7.1: the grid layout is selected and sorted by title. Return nothing from the callback: the object is lost for callbacks that run later, so always return `$data`. Change the version number to `99`: nothing changes and a notice is logged.

## Applies to

Plugins and themes that tune Site Editor screens on WordPress 7.1 and later. The filters do not exist on older versions.
