---
slug: security-release-6-8-3-nav-menu-output
title: "Custom nav menu walkers that print item fields without escaping"
type: ai-mistake
status: released
wordpress: {}
source: "https://wordpress.org/news/2025/09/wordpress-6-8-3-release/"
summary: "Releases 6.8.3 and 6.9.2 fixed stored XSS in nav menus, reachable by users who may edit menus. A custom walker that prints an item title, link, title attribute or class list without escaping has the same flaw in a theme."
fix: "In a custom Walker print the title with esc_html() or wp_kses_post(), the link with esc_url(), the title attribute with esc_attr() and the classes through sanitize_html_class()."
aliases: ["custom walker nav menu", "Walker_Nav_Menu start_el", "nav menu item title xss", "attr_title", "menu item url esc_url", "walker_nav_menu_start_el", "nav menu xss", "custom walker escape"]
updated: 2026-12-20
---

## Why

The fields of a menu item are typed by anyone who may edit menus: the label, the link, the title attribute, the classes and the description. Core's own walker escapes the link attributes (`build_atts()`); the label it prints with filters only, so the label may hold markup that an editor was allowed to save. A theme that writes its own `Walker_Nav_Menu` and prints `$item->title` or `$item->url` as they are reads those fields as trusted, but they are stored input. A `url` can carry a `javascript:` address, which `esc_url()` removes, and the others can hold quotes and tags. Use the escape for each place: `esc_html()` for a label that must be plain text, `wp_kses_post()` for one that may keep simple markup. Filter the class list with `sanitize_html_class()` on each entry. Where you can, extend the core walker and change only what is needed with `nav_menu_link_attributes`, which passes the attributes to the walker for escaping.

## Wrong

```php
<?php
class Acme_Walker extends Walker_Nav_Menu {
	public function start_el( &$output, $item, $depth = 0, $args = null, $id = 0 ) {
		$output .= '<li class="' . implode( ' ', $item->classes ) . '"><a href="' . $item->url . '" title="' . $item->attr_title . '">' . $item->title . '</a>';
	}
}
```

## Right

```php
<?php
class Acme_Walker extends Walker_Nav_Menu {
	public function start_el( &$output, $item, $depth = 0, $args = null, $id = 0 ) {
		$classes = array_map( 'sanitize_html_class', (array) $item->classes );
		$output .= '<li class="' . esc_attr( implode( ' ', $classes ) ) . '"><a href="' . esc_url( $item->url ) . '" title="' . esc_attr( $item->attr_title ) . '">' . esc_html( $item->title ) . '</a>';
	}
}
```

## Test

Give a menu item the title attribute `x" onmouseover="y` and the link `javascript:alert(1)`. The wrong version prints both as given. The right version encodes the quote and drops the unsafe link.

## Applies to

Classic themes and plugins with a custom walker, `walker_nav_menu_start_el` callbacks and code that prints menu item objects. Block themes use the Navigation block, which core escapes.
