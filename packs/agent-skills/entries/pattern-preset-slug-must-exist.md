---
slug: pattern-preset-slug-must-exist
title: "Pattern that uses preset slugs the active theme does not define"
type: guide
status: released
wordpress:
  min: "5.9"
source: "https://developer.wordpress.org/themes/global-settings-and-styles/settings/color/"
summary: "Preset slugs in block attributes such as base and contrast belong to the theme that defines them; WordPress core defaults are different, so check the slug in theme.json first."
fix: "Use slugs from the target theme's theme.json, or core default slugs such as black and white."
aliases: ["Preset Slug", "backgroundColor contrast", "pattern color", "has-contrast-background-color", "pattern palette", "pattern colors"]
updated: 2026-12-20
---

## Why

A block attribute such as `"backgroundColor":"contrast"` only adds the class `has-contrast-background-color`. The color comes from a CSS variable that exists when the active theme's palette has that slug. On any other theme the class is there and the color is missing, so a hero can end up with dark text on a white page or the reverse. The slugs `base`, `contrast`, `primary` and `secondary` come from recent default themes, not from WordPress itself. The core palette uses slugs like `black`, `white`, `cyan-bluish-gray` and `vivid-red`, the core font sizes are `small`, `medium`, `large` and `x-large`, and the default spacing slugs are `20` to `80`. A pattern shipped by a plugin therefore cannot rely on theme slugs.

## Wrong

```html
<!-- wp:group {"backgroundColor":"contrast","textColor":"base"} -->
<div class="wp-block-group has-base-color has-contrast-background-color has-text-color has-background"></div>
<!-- /wp:group -->
```

## Right

```html
<!-- wp:group {"backgroundColor":"black","textColor":"white"} -->
<div class="wp-block-group has-white-color has-black-background-color has-text-color has-background"></div>
<!-- /wp:group -->
```

## Test

Insert the pattern on a theme that does not define the slugs, with the core palette enabled, and check that the colors show. Open the theme's theme.json and confirm every slug used in the pattern is listed.

## Applies to

Patterns from plugins and distributed theme patterns. Patterns written for one theme may use that theme's own slugs when the theme.json defines them.
