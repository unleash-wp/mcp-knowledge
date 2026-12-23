---
slug: admin-menu-bar-svg-icons
title: "Admin menu and admin bar icons: use a registered icon name instead of Dashicons CSS"
type: change
status: released
wordpress:
  min: "7.2"
source: "https://developer.wordpress.org/reference/functions/add_menu_page/"
summary: "Since WordPress 7.2 add_menu_page() and WP_Admin_Bar::add_node() accept the namespaced name of a registered icon and draw it as inline SVG; Dashicons with a registered replacement are swapped when the menu renders."
fix: "Register the icon with wp_register_icon() and pass its collection/name to add_menu_page() or the icon argument of add_node(); do not rely on ::before rules for the icon."
aliases: ["add_menu_page icon", "admin bar icon", "ab-icon", "wp-menu-image", "dashicons replacement", "admin menu svg icon", "add_node icon", "svg-icon admin", "menu icon css before", "get_admin_icon_name_for_dashicon"]
updated: 2026-12-20
---

## Why

Plugins used to give a menu item its icon with a Dashicons class, a data URI, or `'none'` plus a CSS rule on `div.wp-menu-image:before`; the admin bar used an empty `<span class="ab-icon">` and a rule on `.ab-icon:before`. WordPress 7.2 adds a second way. If the `$icon_url` of `add_menu_page()` has the form `collection/icon-name` and the icon is registered, the menu draws the inline SVG of that icon; the admin bar does the same for the new `icon` argument of `add_node()`, wrapped in `<span class="ab-icon svg-icon" aria-hidden="true">`. A name that is valid but not registered still gives the menu item no icon and reports `_doing_it_wrong` since 7.2, so register the icon first (on `init`, see the icon collection entry). The `$menu` global keeps the Dashicons value of core and plugin items; at render time a Dashicon that has a registered replacement is mapped to it, and other Dashicons still use the font. So an item that used a Dashicon with a replacement now holds SVG markup, not a font glyph, and CSS that targets the glyph (`::before`) no longer styles it. In the admin bar the `icon` argument also hides a Dashicon that the node draws in an empty `ab-icon` span or on `.ab-item::before`. Check your admin styling on 7.2 with the Dashicons and the SVG variants, and prefer a registered icon over a CSS rule for the glyph. A data URI SVG with the prefix `data:image/svg+xml;base64,` keeps working as before.

## Right

```php
<?php
add_action(
	'init',
	static function () {
		wp_register_icon_collection( 'acme', array( 'label' => __( 'Acme', 'acme' ) ) );
		wp_register_icon(
			'acme/logo',
			array(
				'label'   => __( 'Acme logo', 'acme' ),
				'content' => '<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M12 3l9 18H3z"/></svg>',
			)
		);
	}
);

add_action(
	'admin_menu',
	static function () {
		add_menu_page( __( 'Acme', 'acme' ), __( 'Acme', 'acme' ), 'manage_options', 'acme', '__return_null', 'acme/logo' );
	}
);
```

## Test

On 7.2 open the dashboard: the menu item shows the triangle. Rename the icon in `add_menu_page()` to `acme/missing` and the item has no icon and `_doing_it_wrong` reports the missing icon.

## Applies to

Plugins and themes that add admin menu items or admin bar nodes on WordPress 7.2 and later. On older versions the string is used as an image URL, so keep a Dashicons fallback if the plugin supports them.
