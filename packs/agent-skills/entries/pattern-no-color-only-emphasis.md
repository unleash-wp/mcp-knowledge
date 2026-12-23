---
slug: pattern-no-color-only-emphasis
title: "Featured plan or state in a pattern shown by color alone"
type: guide
status: released
wordpress:
  min: "6.0"
source: "https://developer.wordpress.org/themes/functionality/accessibility/"
summary: "When a pattern marks a featured plan, a current step or a required field only with a color, people who do not see the color miss it; add text or a shape that says the same."
fix: "Add a visible word such as Recommended, or an icon with a text alternative, next to the color."
aliases: ["color only", "color alone", "featured plan", "plan table highlight", "highlight by color", "use of color"]
updated: 2026-12-21
---

## Why

Plan, comparison, timeline and schedule patterns often mark one column as the best choice, or one step as done, with a different background color and nothing else. A screen reader does not announce the color, and people with color vision deficiency may not see the difference. The theme accessibility guide says color may not be the only way to identify controls, links in text or error messages, and the same reasoning applies to any state a pattern shows.

Say it in words as well: a heading or a small paragraph with "Recommended", "Most popular" or "Completed". Keep the color as an extra. In tables, use real column and row headings so the relation is not only visual. Links in running text need an underline, or a 3:1 contrast to the text around them.

## Wrong

```html
<!-- wp:column {"backgroundColor":"accent"} -->
<div class="wp-block-column has-accent-background-color has-background"><!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Pro</h3>
<!-- /wp:heading --></div>
<!-- /wp:column -->
```

## Right

```html
<!-- wp:column {"backgroundColor":"accent"} -->
<div class="wp-block-column has-accent-background-color has-background"><!-- wp:paragraph -->
<p><?php esc_html_e( 'Recommended', 'acme-theme' ); ?></p>
<!-- /wp:paragraph -->
<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Pro</h3>
<!-- /wp:heading --></div>
<!-- /wp:column -->
```

## Test

View the pattern in grayscale, for example with the rendering emulation in the browser developer tools. The featured item, the current step and every required field must still be clear. Read the pattern with a screen reader: the emphasis must be spoken.

## Applies to

Plan comparison, timeline, schedule and form patterns. Pure decoration that carries no meaning may use color alone.
