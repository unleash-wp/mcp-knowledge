---
slug: pattern-descriptive-link-text
title: "Pattern buttons and links labelled Click here or Read more"
type: guide
status: released
wordpress:
  min: "6.0"
source: "https://developer.wordpress.org/themes/functionality/accessibility/"
summary: "Button and link text in a pattern names the action or the destination, because screen reader users often hear links as a list without the text around them."
fix: "Replace Click here, Read more and Learn more with the action or the page, such as View our services."
aliases: ["link text", "read more link", "click here", "button label", "ambiguous link", "learn more link"]
updated: 2026-12-21
---

## Why

Screen readers can list all links and buttons of a page. In that list a pattern with three "Learn more" buttons gives three identical entries, and the user cannot tell where each one goes. The WordPress theme accessibility guide asks for link text that describes the target "even when the text is read out of context", and the accessibility-ready requirements forbid ambiguous link text.

Write the action or the destination into the visible text: "View our services", "Download the 2026 report", "Read the case study". When the design must stay short, keep the visible text and add the missing part as visually hidden text with the `screen-reader-text` class, which every theme has to style. Translate the words, the pattern is PHP.

## Wrong

```html
<!-- wp:buttons -->
<div class="wp-block-buttons"><!-- wp:button -->
<div class="wp-block-button"><a class="wp-block-button__link wp-element-button" href="/services/">Click here</a></div>
<!-- /wp:button --></div>
<!-- /wp:buttons -->
```

## Right

```html
<!-- wp:buttons -->
<div class="wp-block-buttons"><!-- wp:button -->
<div class="wp-block-button"><a class="wp-block-button__link wp-element-button" href="/services/"><?php esc_html_e( 'View our services', 'acme-theme' ); ?></a></div>
<!-- /wp:button --></div>
<!-- /wp:buttons -->
```

## Test

Read only the button and link texts of the pattern, one after another. Each one must make clear where it leads or what it does. A screen reader link list (rotor) must show no two identical texts with different targets.

## Applies to

Buttons, links and Read More blocks in patterns and templates. In running text a link may lean on its sentence, but a button stands alone.
