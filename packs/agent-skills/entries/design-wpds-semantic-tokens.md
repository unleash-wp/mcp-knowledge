---
slug: design-wpds-semantic-tokens
title: "Hard-coded values in WordPress admin UI instead of design tokens"
type: guide
status: released
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/07/31/design-system-theming-in-wordpress-7-1/"
summary: "In UI built on the WordPress Design System use the semantic --wpds-* custom properties, chosen by purpose, instead of literal colors, sizes and radii."
fix: "Replace literal values with the --wpds-* token that describes the role and load the token stylesheet in every document."
aliases: ["Design System Tokens", "wpds", "WordPress Design System", "--wpds", "Admin UI Tokens", "wp-theme Stylesheet", "Design Tokens"]
updated: 2026-12-20
---

## Why

Hard-coded values such as `#3858e9` or `16px` stay as they are when the admin color scheme, a theme provider or a dark surface changes the design. The WordPress Design System offers tokens as CSS custom properties that carry a purpose. A name is built from type, property, target and tone, for example `--wpds-color-background-interactive-brand-strong`, `--wpds-dimension-padding-lg` or `--wpds-border-radius-sm`. Pick the token by what you style and which property you set. The token package is not the theme.json system of block themes. The stylesheet that defines the values must be present in every document that renders the UI, including each iframe. Since WordPress 7.1 it is registered as the `wp-theme` style handle, which plugins can use as a dependency, so a separate app shell or popup window should enqueue that handle.

## Wrong

```css
.acme-panel {
	background: #3858e9;
	padding: 16px;
	border-radius: 2px;
	color: #fff;
}
```

## Right

```css
.acme-panel {
	background: var(--wpds-color-background-interactive-brand-strong);
	padding: var(--wpds-dimension-padding-lg);
	border-radius: var(--wpds-border-radius-sm);
	color: var(--wpds-color-foreground-interactive-brand-strong);
}
```

## Test

Check that each used token exists in the generated token reference of the package. Change the color seed in a theme provider or the admin color scheme and confirm that the panel follows. A missing stylesheet shows as unstyled values.

## Applies to

Admin and editor UI that uses `@wordpress/ui`, `@wordpress/theme` or the Gutenberg design system. The `wp-theme` style handle exists since WordPress 7.1.
