---
slug: theme-minimum-block-theme-files
title: "Block theme without the two required files"
type: guide
status: released
wordpress:
  min: "5.9"
source: "https://developer.wordpress.org/themes/block-themes/theme-structure/"
summary: "A block theme needs a style.css with the theme header and a templates/index.html; without the template WordPress does not treat the theme as a block theme."
fix: "Create style.css with a header and templates/index.html, then add theme.json and parts."
aliases: ["block theme structure", "templates/index.html", "style.css Header", "create block theme", "theme scaffold", "theme structure", "new theme", "block theme from scratch", "create a theme", "theme files"]
updated: 2026-12-20
---

## Why

WordPress recognizes a block theme by `templates/index.html`, the fallback template, and takes the name and details from the header of `style.css`. A folder that only holds a theme.json is not a block theme. The files theme.json, `parts/header.html` and `parts/footer.html` are optional but expected in practice. Template parts have to live in the `parts` folder and templates in `templates`. Patterns go in `patterns`, style variations in `styles`. A wrong folder name means the file is simply not found. Starting from a known good export, such as the one made by the Create Block Theme plugin, saves guessing.

## Right

```css
/*
Theme Name: Acme Block Theme
Text Domain: acme-block-theme
Version: 1.0.0
Requires at least: 6.6
Requires PHP: 7.4
*/
```

## Test

Activate the theme on a test site and open Appearance. The Editor entry must be available, and the front end must render through `templates/index.html`. Open the Site Editor and check that the templates and parts are listed.

## Applies to

New block themes and conversions of classic themes. The file layout is: style.css, theme.json, templates/index.html, parts/header.html and parts/footer.html.
