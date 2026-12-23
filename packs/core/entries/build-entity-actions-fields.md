---
slug: build-entity-actions-fields
title: "How to add actions and fields to the new entity lists"
type: guide
status: released
wordpress:
  min: "7.2"
source: "https://developer.wordpress.org/reference/functions/wp_register_entity_actions/"
summary: "Register plain-data definitions with wp_register_entity_actions() on wp_entity_actions_api_init and wp_register_entity_fields() on wp_entity_fields_api_init; the JavaScript parts come from a script module."
fix: "Hook wp_entity_actions_api_init and wp_entity_fields_api_init, pass origin, kind, name and a list of definitions with an id, and name a script module for the callbacks."
aliases: ["entity actions", "entity fields", "dataviews action", "list table action", "bulk action", "row action", "add field to list", "wp_register_entity_actions", "wp_register_entity_fields", "add a custom action to a list"]
updated: 2026-12-20
---

## Why

The new lists in the admin read their actions and fields from two registries, new in 7.2. A definition holds only plain data: `id`, `label`, `supportsBulk` and similar. Anything that is JavaScript, such as a `callback`, a `RenderModal` or an `isEligible`, cannot be declared in PHP: it comes from a script module whose default export maps each id to those properties, and you name that module as the last argument. Register only inside the registry actions, `wp_entity_actions_api_init` and `wp_entity_fields_api_init`; elsewhere the call logs a notice and does nothing. An id can be registered once, so unregister first to replace it. `$origin` is your plugin or theme slug, `$kind` is for example `postType` and `$name` is for example `page`. Field types are limited to those DataViews has a control for, for example `text`, `integer`, `datetime` and `email`. The registered fields appear at the REST route `/wp/v2/entity-fields`. Change a field that exists with `wp_update_entity_fields()`. An action is only a button: it grants no permission, so the code behind it, or the REST route it calls, must check the rights itself. Older WordPress never fires these actions, so the code needs no version check.

## Right

```php
<?php
add_action(
	'wp_entity_actions_api_init',
	function () {
		wp_register_script_module( 'acme/entity-actions', plugins_url( 'build/entity-actions.js', __FILE__ ), array(), '1.0.0' );
		wp_register_entity_actions(
			'acme',
			'postType',
			'page',
			array(
				array(
					'id'           => 'acme-archive',
					'label'        => __( 'Archive', 'acme' ),
					'supportsBulk' => true,
				),
			),
			'acme/entity-actions'
		);
	}
);

add_action(
	'wp_entity_fields_api_init',
	function () {
		wp_register_entity_fields(
			'acme',
			'postType',
			'page',
			array(
				array(
					'id'    => 'acme_subtitle',
					'type'  => 'text',
					'label' => __( 'Subtitle', 'acme' ),
				),
			)
		);
	}
);
```

## Test

On 7.2 call `wp_get_registered_entity_actions( 'postType', 'page' )` after `init` and check that `acme-archive` is listed with `origin.registeredBy` set to your slug. Fetch `/wp/v2/entity-fields?kind=postType&name=page` as an administrator (both parameters are required) and look for `acme_subtitle`. Call the register function from `init`: it must log a notice and register nothing.

## Applies to

Plugins that extend the new DataViews lists. This guide covers the PHP definitions only. The script module that provides callbacks is registered with `wp_register_script_module()`, and the definitions do not move data: a field only describes a value that the entity already has.
