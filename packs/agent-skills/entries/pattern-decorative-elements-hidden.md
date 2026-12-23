---
slug: pattern-decorative-elements-hidden
title: "Decorative shapes and icons in a pattern read out by screen readers"
type: guide
status: released
wordpress:
  min: "6.0"
source: "https://developer.wordpress.org/themes/functionality/accessibility/"
summary: "Purely decorative markup in a pattern, such as inline SVG shapes, icons next to text or empty divs, needs aria-hidden=\"true\" so screen readers skip it."
fix: "Add aria-hidden=\"true\" to decorative elements, and use the Spacer block for empty space."
aliases: ["aria-hidden", "decorative icon", "decorative element", "spacer accessibility", "separator screen reader", "svg screen reader"]
updated: 2026-12-21
---

## Why

A screen reader announces what is in the markup. An inline SVG without a hidden flag can be read as "image" or as its path data, an icon next to the text "Call us" is read twice, and a horizontal rule is announced as a separator. The theme accessibility guide says decorative images shown together with text should be hidden with `aria-hidden`.

Core blocks handle part of this. The Spacer block saves `aria-hidden="true"` on its empty div, so use it for space instead of empty paragraphs or custom divs. The icons of the Social Icons block already carry `aria-hidden="true"`. The Separator block saves an `hr`, which is announced as a separator: use it where the content really changes topic, and use spacing or a border for pure decoration. Custom HTML and inline SVG in a pattern need the attribute added by hand. Never put `aria-hidden` on anything that can take focus, such as a link or a button.

## Wrong

```html
<!-- wp:html -->
<p class="acme-contact"><svg viewBox="0 0 24 24"><path d="M6 2h12v20H6z"/></svg> Call us</p>
<!-- /wp:html -->
```

## Right

```html
<!-- wp:html -->
<p class="acme-contact"><svg viewBox="0 0 24 24" aria-hidden="true" focusable="false"><path d="M6 2h12v20H6z"/></svg> Call us</p>
<!-- /wp:html -->
```

## Test

Go through the pattern with a screen reader or the accessibility tree in the browser developer tools. Decorative shapes, icons next to text and empty spacing must not appear. Every link and button must still be reachable with the Tab key.

## Applies to

Custom HTML, inline SVG and decorative wrappers in patterns and templates. An icon that stands alone as a link or button is not decoration: it needs an accessible name instead.
