---
slug: classic-theme-widget-areas
title: "Classic theme sidebars: register_sidebar() on widgets_init and dynamic_sidebar()"
type: guide
status: released
wordpress:
  min: "2.8"
source: "https://developer.wordpress.org/themes/classic-themes/functionality/sidebars/"
summary: "Register a widget area in a function on widgets_init with a unique id and wrapper markup, print it with is_active_sidebar() and dynamic_sidebar(), and give the wrappers %1$s and %2$s so widgets get unique ids and classes."
fix: "Call register_sidebar() on widgets_init only, use the same id in dynamic_sidebar(), and check is_active_sidebar() before printing the wrapper."
aliases: ["register_sidebar", "dynamic_sidebar", "is_active_sidebar", "widgets_init", "widget area", "before_widget", "before_title", "sidebar.php", "register_sidebars"]
updated: 2026-12-20
---

## Why

Core runs the action `widgets_init` from `init` (priority 1); that is where themes and plugins add areas, and the core widgets are registered around it. Register an area on that action and not earlier or later. Each area needs a unique `id`; without one core builds a number such as `sidebar-1`, which can change when areas are added or removed, and it reports a `_doing_it_wrong()` notice.

`before_widget` should contain `%1$s` for the widget id and `%2$s` for its classes, and `before_title` and `after_title` wrap the title. Without them the classes that styles and widget scripts rely on are missing. In the template call `dynamic_sidebar( 'sidebar-main' )` with the registered id. It returns false when the area is unknown or empty, but the wrapper you print around it stays, so test `is_active_sidebar()` first to avoid an empty `aside`. The `name` and `description` are shown to the user, so wrap them in `__()`.

## Right

```php
<?php
add_action(
	'widgets_init',
	function () {
		register_sidebar(
			array(
				'id'            => 'sidebar-main',
				'name'          => __( 'Main sidebar', 'acme' ),
				'description'   => __( 'Shown next to posts.', 'acme' ),
				'before_widget' => '<section id="%1$s" class="widget %2$s">',
				'after_widget'  => '</section>',
				'before_title'  => '<h2 class="widget-title">',
				'after_title'   => '</h2>',
			)
		);
	}
);

// sidebar.php
if ( is_active_sidebar( 'sidebar-main' ) ) {
	echo '<aside>';
	dynamic_sidebar( 'sidebar-main' );
	echo '</aside>';
}
```

## Test

Open Appearance and Widgets: Main sidebar is listed. Add a widget and check the page source for `class="widget widget_..."` and a unique id. Empty the area and check that the `aside` is gone.

## Applies to

Classic themes and hybrid themes. Block themes can still use classic sidebars when a theme registers them.
