---
slug: wp-tooltip-and-toggletip-functions
title: "wp_get_tooltip() and wp_get_toggletip(): accessible help in the admin instead of title attributes"
type: change
status: released
topic: plugin-basics
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/08/03/introducing-name-and-informational-tool-tips-in-wordpress-7-1/"
summary: "Since WordPress 7.1 wp_get_tooltip() shows the name of an icon-only control and wp_get_toggletip() shows longer help on click; both return span markup that needs the wp-tooltip style and script."
fix: "Print the returned markup, enqueue wp-tooltip where the script is not loaded already, and keep a visible text label wherever space allows."
aliases: ["wp_get_tooltip", "wp_get_toggletip", "wp-tooltip", "wp-tooltip__bubble", "popover hint admin", "title attribute tooltip admin", "accessible tooltip wordpress", "help icon toggletip"]
updated: 2026-12-20
---

## Why

A `title` attribute is not reachable by keyboard or touch. WordPress 7.1 adds two helpers for the classic admin. `wp_get_tooltip( $content, $args )` gives an icon-only button or link a visible name; the plain text is also the accessible name. `wp_get_toggletip( $content, $args )` adds a help button that opens a popover with longer text, and it has a close button. Both return a string and print nothing, and an empty `$content` returns an empty string. The text is plain text.

The arguments are `id` (generated if empty), `button` (your own `button` markup, or an `a` for tooltips, which the helper completes), `icon` (a Dashicons class, default `dashicons-editor-help`), `class`, and for toggletips `label` (default Help) and `close_label` (default Close). The markup is made of `span` elements so it can sit inside a paragraph, and uses the Popover API.

The CSS is loaded on all admin screens. The script `wp-tooltip` is loaded with the post meta boxes and the login screen only, so enqueue it yourself elsewhere, and the style on the front end if you use it there. Core uses a toggletip for Remember Me and tooltips on the meta box order buttons. These helpers fill gaps; visible text next to the control, or `aria-describedby` text, is still better.

## Right

```php
<?php
add_action(
	'admin_enqueue_scripts',
	static function () {
		wp_enqueue_style( 'wp-tooltip' );
		wp_enqueue_script( 'wp-tooltip' );
	}
);

// Inside a settings screen.
echo wp_get_toggletip(
	__( 'Choose how often the cache is cleared.', 'acme' ),
	array(
		'id'    => 'acme-cache-help',
		'label' => __( 'About cache', 'acme' ),
	)
);
```

## Test

Open the screen on 7.1 and press Tab to the help button, then Enter: the popover opens and Escape closes it. Remove the `wp_enqueue_script` call on a screen that has no meta boxes: the button does nothing.

## Applies to

Plugins that add admin controls on WordPress 7.1 and later; guard the calls with `function_exists()` for older versions.
