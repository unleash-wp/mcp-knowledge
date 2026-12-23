---
slug: design-system-wp-theme-tokens
title: "Design tokens (--wpds-*) from the wp-theme style and the ThemeProvider component"
type: change
status: released
topic: admin-screens
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/07/31/design-system-theming-in-wordpress-7-1/"
summary: "Since WordPress 7.1 the wp-theme style handle provides --wpds-* CSS variables and the wp-theme script handle provides ThemeProvider, which sets color, cursor and corner radius for a part of the page."
fix: "Depend on wp-theme, use --wpds-* variables in plugin CSS instead of fixed colors and radii, and wrap themed screens in ThemeProvider."
aliases: ["wp-theme stylesheet", "--wpds-color", "--wpds-border-radius", "--wpds-dimension-padding", "ThemeProvider", "@wordpress/theme", "@wordpress/ui", "design tokens wordpress", "admin color scheme tokens", "cornerRadius pronounced"]
updated: 2026-12-20
---

## Why

Plugin admin screens used fixed hex colors and pixel radii, so they did not follow the admin color scheme or later design changes. WordPress 7.1 registers a `wp-theme` style whose CSS custom properties are semantic design tokens, for example `--wpds-color-background-surface-neutral-strong`, `--wpds-color-foreground-content-neutral`, `--wpds-color-stroke-surface-neutral-weak`, `--wpds-border-width-xs`, `--wpds-border-radius-lg` and `--wpds-dimension-padding-2xl`. Add `wp-theme` to the dependencies of your style, for example `wp_enqueue_style( 'acme-admin', $url, array( 'wp-theme' ), '1.0.0' )` on `admin_enqueue_scripts`, and the variables are there. The components of `@wordpress/ui` are built on them, and 7.1 uses them to apply the user's color scheme to the Site Editor. Most plugins should use components and touch tokens only for their own layouts.

The `wp-theme` script handle exposes one component, `ThemeProvider` from `@wordpress/theme`. It overrides the tokens for the area it wraps. Props are `color.primary` and `color.background` (opaque seed colors, from which a color ramp is made; contrast is aimed at but not guaranteed, so check it), `cursor.control`, `cornerRadius` (`none`, `subtle`, `moderate` or `pronounced`), and `isRoot`, which also themes the root element and may be used once per document.

## Right

```css
.acme-card {
	background-color: var(--wpds-color-background-surface-neutral-strong);
	color: var(--wpds-color-foreground-content-neutral);
	border: var(--wpds-border-width-xs) solid var(--wpds-color-stroke-surface-neutral-weak);
	border-radius: var(--wpds-border-radius-lg);
	padding: var(--wpds-dimension-padding-2xl);
}
```

## Test

Load the screen on 7.1 and inspect `.acme-card`: the variables resolve. Remove `wp-theme` from the dependencies: the variables are undefined and the card has no background. Wrap the screen in `ThemeProvider` with `cornerRadius="pronounced"`: the radius grows.

## Applies to

Admin screens of plugins on WordPress 7.1 and later. The tokens spread to more of the admin in later releases; on older versions the handle does not exist, and a style that depends on it is not printed at all, so register it only when `wp_style_is( 'wp-theme', 'registered' )` is true.
