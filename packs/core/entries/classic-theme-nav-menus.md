---
slug: classic-theme-nav-menus
title: "Classic theme menus: register_nav_menus(), theme_location and fallback_cb"
type: guide
status: released
wordpress:
  min: "3.0"
source: "https://developer.wordpress.org/themes/classic-themes/functionality/navigation-menus/"
summary: "A theme registers menu locations on after_setup_theme and prints one with wp_nav_menu( array( 'theme_location' => ... ) ); without an assigned menu core falls back to wp_page_menu() unless fallback_cb is false."
fix: "Register the location, print it with the same key and set fallback_cb to false when a missing menu should print nothing; escape any text you add."
aliases: ["register_nav_menus", "register_nav_menu", "wp_nav_menu", "theme_location", "fallback_cb", "wp_page_menu", "has_nav_menu", "menu_class", "container", "primary menu", "menu not showing"]
updated: 2026-12-20
---

## Why

A menu is created by the site owner under Appearance, and the theme only offers named places for it. Register the places with `register_nav_menus()` on `after_setup_theme`; the array key is the location ID and the value is the label. In the template call `wp_nav_menu()` with the same ID as `theme_location`. A call without `theme_location` prints the first menu that has items, which is rarely what the theme means.

When no menu is assigned to the location, `wp_nav_menu()` calls `fallback_cb`, whose default is `wp_page_menu`: it prints a list of pages inside a `div` with the class set by `menu_class`. That fallback looks different from the real menu and ignores your `items_wrap`. Pass `'fallback_cb' => false` to print nothing, or guard the block with `has_nav_menu( 'primary' )`. `container` defaults to `div`; set it to `false` or `nav` to control the wrapper, and add an `aria-label` through `container_aria_label` when a page has more than one navigation.

## Right

```php
<?php
add_action(
	'after_setup_theme',
	function () {
		register_nav_menus(
			array(
				'primary' => __( 'Primary menu', 'acme' ),
				'footer'  => __( 'Footer menu', 'acme' ),
			)
		);
	}
);

// header.php
if ( has_nav_menu( 'primary' ) ) {
	wp_nav_menu(
		array(
			'theme_location'       => 'primary',
			'container'            => 'nav',
			'container_aria_label' => __( 'Primary', 'acme' ),
			'fallback_cb'          => false,
		)
	);
}
```

## Test

Open Appearance and Menus: both locations are listed. With no menu assigned the header prints nothing. Assign a menu and check the markup is inside a `nav` that has an `aria-label`.

## Applies to

Classic themes and hybrid themes. `container_aria_label` exists since 5.5.
