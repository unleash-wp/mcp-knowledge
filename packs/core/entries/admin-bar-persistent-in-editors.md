---
slug: admin-bar-persistent-in-editors
title: "Admin bar nodes now show in the post and site editor: hide yours with get_current_screen()"
type: change
status: released
topic: admin-screens
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/07/13/consistent-navigation-in-wordpress-7-1-with-persistent-toolbar/"
summary: "WordPress 7.1 shows the toolbar in the post editor and the Site Editor by default, so nodes added with WP_Admin_Bar::add_node() now appear there; only Distraction Free mode hides it."
fix: "Check that your node works in the editor, or skip adding it when the current screen is the site editor or any block editor."
aliases: ["admin_bar_menu editor", "toolbar in site editor", "persistent toolbar", "add_node block editor", "is_block_editor admin bar", "site-editor screen id", "distraction free toolbar", "back button chevron editor"]
updated: 2026-12-20
---

## Why

Before 7.1 the toolbar could appear in the post editor when fullscreen mode was off, and never in the Site Editor. In 7.1 it is part of the editor chrome on both, except in Distraction Free mode. The W logo keeps opening the About page, the site icon opens the site menu, and the editor gets a chevron as a back button. A plugin node added on `admin_bar_menu` with `add_node()` is now visible while a person edits, with the page still in the editor's client-side navigation. Check that links, counters and any script of the node work there, and look at the width of long titles.

To keep a node out of the editors, test the screen when you add it. `get_current_screen()` is only available in the admin, so guard it with `function_exists()`; the toolbar also runs on the front end. The screen id of the Site Editor is `site-editor`, and `$screen->is_block_editor()` is true on any block editor screen.

## Right

```php
<?php
add_action(
	'admin_bar_menu',
	static function ( WP_Admin_Bar $wp_admin_bar ) {
		$screen = function_exists( 'get_current_screen' ) ? get_current_screen() : null;
		if ( $screen && $screen->is_block_editor() ) {
			return;
		}
		$wp_admin_bar->add_node(
			array(
				'id'    => 'acme-status',
				'title' => __( 'Acme status', 'acme' ),
				'href'  => admin_url( 'admin.php?page=acme' ),
			)
		);
	},
	100
);
```

## Test

Open the post editor and the Site Editor on 7.1: the node is absent. Open the dashboard and a front-end page: the node shows. Remove the check: the node also shows in the editors.

## Applies to

Plugins that add nodes to the admin bar on WordPress 7.1 and later.
