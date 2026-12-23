---
slug: theme-json-slug-kebab-case
title: "CSS variable of a theme.json preset written with the raw slug"
type: ai-mistake
status: released
wordpress:
  min: "5.8"
source: "https://developer.wordpress.org/reference/functions/_wp_to_kebab_case/"
summary: "WordPress turns preset slugs and custom keys into kebab case before it prints the CSS variable, so a slug like 3xl becomes 3-xl and cardShadow becomes card-shadow."
fix: "Use the hyphenated name that WordPress prints, such as --wp--preset--font-size--3-xl."
aliases: ["--wp--preset", "--wp--custom", "Preset Slug", "empty CSS variable", "kebab case", "camelCase Custom", "var() Fallback", "colors", "fonts", "typography", "palette"]
signals:
  - match: '\bvar\(\s*--wp--(?:preset|custom)--[a-z-]+--\d+[a-z]'
    class: context
    language: php
    condition: "the name is a reference to a theme.json variable, not a variable that hand-written CSS defines"
  - match: '\bvar\(\s*--wp--custom--[A-Za-z-]*[a-z][A-Z]'
    class: context
    language: js
    condition: "the name is a reference to a theme.json custom value, not a variable that hand-written CSS defines"
updated: 2026-12-20
---

## Why

A variable reference that uses the slug as typed resolves to nothing, and the browser silently takes the fallback or drops the declaration. WordPress runs each preset slug and each key under `settings.custom` through `_wp_to_kebab_case()` before it prints the variable. It splits at digit and letter boundaries and at camelCase changes, lowercases the pieces and joins them with hyphens. A slug `3xl` is printed as `3-xl`, `2xs` as `2-xs` and `cardShadow` as `card-shadow`. Slugs such as `x-large` or `50` stay as they are, which hides the problem until the first slug with a digit followed by a letter.

## Wrong

```css
.hero-title {
	font-size: var(--wp--preset--font-size--3xl);
	box-shadow: var(--wp--custom--cardShadow);
}
```

## Right

```css
.hero-title {
	font-size: var(--wp--preset--font-size--3-xl);
	box-shadow: var(--wp--custom--card-shadow);
}
```

## Test

In the browser inspector open the computed styles of the root element and look for the variable name that WordPress prints, then copy that exact name. A reference that is missing there is wrong.

## Applies to

CSS, PHP and JavaScript that read variables made from `settings.color`, `settings.typography`, `settings.spacing` presets and `settings.custom`. In theme.json values use the `var:preset|type|slug` form instead.
