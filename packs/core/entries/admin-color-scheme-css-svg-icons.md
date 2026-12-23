---
slug: admin-color-scheme-css-svg-icons
title: "Admin color schemes and icon CSS must also style the SVG element, not only ::before"
type: change
status: released
topic: admin-screens
wordpress:
  min: "7.2"
source: "https://make.wordpress.org/core/2026/11/05/svg-icons-in-the-admin-bar-and-menu-in-wordpress-7-2/"
summary: "Core admin menu and admin bar icons are inline SVG in 7.2, so CSS that colors, hides or replaces a Dashicon through ::before misses the new element unless the rule also targets the icon element."
fix: "Add the icon element (.wp-menu-image, .ab-icon, svg) next to each ::before selector, set content and size when replacing a glyph with an image, and target menu items by id or menu-icon class."
aliases: ["wp-menu-image before", "ab-icon before", "admin color scheme icons", "wp_admin_css_color icon colors", "hide admin menu icon css", "dashicons-admin-post before", "ab-item before", "adminbarsearch icon", "collapse-button-icon", "admin bar node title ab-icon span"]
updated: 2026-12-20
---

## Why

A rule such as `#adminmenu div.wp-menu-image::before { color: ... }` colors a font glyph. In 7.2 core icons are inline SVG that inherit color from their element, so the glyph rule does nothing; core adds best-effort fallbacks for color schemes, but not for every case. Write each rule for both: keep the `::before` selector and add the element, for example `.wp-menu-image` or `.ab-icon`. Hiding needs the same (`display: none` on the element or `svg`). A glyph replaced through `.ab-item::before` on the nodes edit, customize, site-editor, my-sites, site-name or my-account needs the same `content` on `.ab-item .ab-icon::before`. Swapping in an image needs `content: ""` and an explicit size, since core no longer creates the box. The class `.dashicons-admin-post` no longer marks a menu item in a way you can style; use the item id or `menu-icon-post`. In PHP, core admin bar nodes no longer carry `<span class="ab-icon">` in the title and use the new `icon` argument, except `wp-logo`, so code that looks for the empty span finds nothing. Menu data still holds the `dashicons-*` value.

## Right

```css
/* Works on 7.2 and on older versions. */
#adminmenu div.wp-menu-image,
#adminmenu div.wp-menu-image::before {
	color: #c3c4c7;
}

#wpadminbar #wp-admin-bar-edit > .ab-item::before,
#wpadminbar #wp-admin-bar-edit > .ab-item .ab-icon::before {
	content: "\f319";
}
```

## Test

On 7.2 load the admin with your color scheme: menu and admin bar icons have the intended color at rest, hover and focus, also on the mobile layout.

## Applies to

Custom admin color schemes, white-label plugins and admin themes on WordPress 7.2 and later.
