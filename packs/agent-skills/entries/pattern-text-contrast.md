---
slug: pattern-text-contrast
title: "Pattern text color that is too light for its background"
type: guide
status: released
wordpress:
  min: "6.0"
source: "https://developer.wordpress.org/themes/functionality/accessibility/"
summary: "Text and background colors in a pattern need a contrast ratio of at least 4.5:1, or 3:1 for large text, measured with the colors of the theme the pattern runs on."
fix: "Check each text and background pair in the target theme's palette and pick a pair that reaches 4.5:1."
aliases: ["color contrast", "text contrast", "WCAG AA contrast", "light gray text", "contrast ratio", "text on image"]
updated: 2026-12-21
---

## Why

WordPress code is expected to meet WCAG 2.2 level AA. Body text needs a contrast ratio of at least 4.5:1 to its background. Large text needs 3:1; large means at least 18 point, or 14 point bold. The ratios are limits, so 4.49:1 fails. Generated patterns often put light gray text on white, or white text on a mid tone brand color, because it looks calm.

A pattern only names preset slugs such as `textColor` and `backgroundColor`. The real colors come from the palette of the active theme, so the same pattern can pass on one theme and fail on the next. Text on a Cover block depends on the image and on the overlay: set a `dimRatio` high enough that the text stays readable on every part of the image.

## Wrong

```html
<!-- wp:group {"style":{"color":{"background":"#ffffff","text":"#b0b0b0"}}} -->
<div class="wp-block-group has-text-color has-background" style="color:#b0b0b0;background-color:#ffffff"><p>Free shipping on all orders.</p></div>
<!-- /wp:group -->
```

## Right

```html
<!-- wp:group {"style":{"color":{"background":"#ffffff","text":"#595959"}}} -->
<div class="wp-block-group has-text-color has-background" style="color:#595959;background-color:#ffffff"><p>Free shipping on all orders.</p></div>
<!-- /wp:group -->
```

## Test

For every text and background pair in the pattern, look up the hex values in the theme palette and compute the ratio with a contrast checker; #b0b0b0 on white is about 2.1:1, #595959 on white is about 7:1. Check text on images and gradients at its lightest spot. Color choices that look borderline need a person to judge.

## Applies to

All patterns, templates and block markup with text colors, backgrounds, gradients or Cover blocks. Logos and purely decorative text have no contrast requirement.
