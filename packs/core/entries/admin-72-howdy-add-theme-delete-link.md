---
slug: admin-72-howdy-add-theme-delete-link
title: "Admin 7.2: Howdy moved into the user menu, Add Theme is back at position 6, .delete-link"
type: change
status: released
topic: admin-screens
wordpress:
  min: "7.2"
source: "https://make.wordpress.org/core/2026/11/19/miscellaneous-developer-changes-in-wordpress-7-2/"
summary: "In 7.2 the my-account admin bar title holds only name and avatar and the Howdy text is in the user-info node, Appearance gets an Add Theme item at key 6 that shifts later items by one, and .delete-link styles destructive links."
fix: "Edit the user-info node for the greeting, remove or find Appearance items by slug and not by numeric key, and use .delete-link on plain links."
aliases: ["Howdy admin bar", "my-account node title", "user-display-name", "user-info node", "submenu themes.php key", "remove_submenu_page theme-install.php", "Add Theme menu", "delete-link class", "button-link-delete"]
updated: 2026-12-20
---

## Why

Three admin changes can break code that looked at markup or array positions. The top-level `my-account` node of the admin bar now shows `<span class="display-name user-display-name">` and the avatar; `Howdy, %s` moved to the `user-info` node inside the menu. The string is unchanged, so a `gettext` filter now changes the menu text. Code that runs `str_replace()` on the title of `my-account` no longer finds Howdy; change `user-info`, or set `my-account` after core adds it at priority 9991 of `admin_bar_menu`. The `.username` span is always printed, with `hidden` when it equals the display name; keep `.username[hidden]` hidden in your CSS. On single sites Appearance > Add Theme is a submenu item again at key 6 in `$submenu['themes.php']`, so Editor, Customize, Widgets, Fonts and Menus move down by one; Header and Background keep 15 and 20. Code that unsets or replaces by number now touches another item. A new `.delete-link` class gives a plain `<a>` the red of `.button-link-delete` in each color scheme; the default Fresh scheme loads no color scheme stylesheet, so it has no effect there.

## Right

```php
<?php
add_action(
	'admin_menu',
	static function () {
		remove_submenu_page( 'themes.php', 'theme-install.php' );
	},
	999
);
```

## Test

On 7.2 print `$submenu['themes.php']` and find Add Theme at key 6. View the admin bar: the top item shows the name only, and the Howdy line is in the menu on hover.

## Applies to

Plugins that change the admin bar, the Appearance menu or admin color schemes, on WordPress 7.2 and later.
