---
slug: pattern-heading-levels-in-order
title: "Pattern headings that skip levels or add a second h1"
type: guide
status: released
wordpress:
  min: "6.0"
source: "https://developer.wordpress.org/themes/functionality/accessibility/"
summary: "Headings in a content pattern start at h2, because the page title is the h1, and go down one level at a time without skipping from h2 to h4 or h5."
fix: "Use level 2 for the top heading of the pattern and add one level for each subsection."
aliases: ["heading level", "heading order", "h1 h2 h3", "heading structure", "wp:heading level", "screen reader headings"]
updated: 2026-12-21
---

## Why

Screen reader users jump through a page by its headings and use the levels to see what belongs together. A pattern that goes from h2 straight to h5, or picks a level for its font size, breaks that outline. On a normal page the template already renders the title as the h1, so a pattern dropped into the content starts at h2. Below that, go down one level at a time: h2, h3, h4. Going back up is fine, an h2 may follow an h4 when a new section starts.

Pick the level for the structure and the size for the look. The Heading block keeps the two apart: `level` sets the tag, and a font size preset changes the size, so a small h2 or a large h3 needs no wrong level. The WordPress accessibility-ready requirements list "Headings with meaningful structure" for this reason.

## Wrong

```html
<!-- wp:heading -->
<h2 class="wp-block-heading">Our services</h2>
<!-- /wp:heading -->
<!-- wp:heading {"level":5} -->
<h5 class="wp-block-heading">Web design</h5>
<!-- /wp:heading -->
```

## Right

```html
<!-- wp:heading -->
<h2 class="wp-block-heading">Our services</h2>
<!-- /wp:heading -->
<!-- wp:heading {"level":3,"fontSize":"small"} -->
<h3 class="wp-block-heading has-small-font-size">Web design</h3>
<!-- /wp:heading -->
```

## Test

Insert the pattern into a page and open the Document Overview (List View, Outline tab). The outline must show no skipped level and no second h1. A screen reader heading list must show the same order.

## Applies to

Content patterns for pages and posts. A pattern meant as the page header of a template, which replaces the post title, may contain the one h1 of the page. Fixed areas such as a footer keep the same levels on every page.
