---
slug: pattern-search-and-social-use-core-blocks
title: "Search form or social links in a pattern built as custom HTML"
type: guide
status: released
wordpress:
  min: "6.0"
source: "https://developer.wordpress.org/block-editor/reference-guides/core-blocks/"
summary: "The Search and Social Icons blocks render accessible names on their own; a pattern that rebuilds them in custom HTML usually loses the label of the field and the names of the icon links."
fix: "Use core/search and core/social-links in patterns and set a label for each, instead of hand-written form and icon markup."
aliases: ["search label", "search field label", "social icons label", "icon link accessible name", "404 pattern search", "form label pattern"]
updated: 2026-12-21
---

## Why

A search field needs a label that assistive technology can read, and an icon link needs a name. The Search block always prints a `label` element tied to the field. When `showLabel` is false it keeps the label and only hides it with `screen-reader-text`, and with an empty `label` it falls back to "Search". The Social Icons block puts the link text into a span: the `label` attribute when set, otherwise the service name such as "Instagram", visually hidden unless `showLabels` is on. A hand-written `<input type="search">` with only a placeholder, or an `<a>` that holds nothing but an SVG, has none of this.

In a 404 or no-results pattern, put a sentence before the Search block that says what the visitor can do next, so the field has context.

## Wrong

```html
<!-- wp:html -->
<form action="/"><input type="search" name="s" placeholder="Search"></form>
<a href="https://social.example.com/acme"><svg viewBox="0 0 24 24"><path d="M2 2h20v20H2z"/></svg></a>
<!-- /wp:html -->
```

## Right

```html
<!-- wp:search {"label":"Search the site","showLabel":false,"buttonText":"Search"} /-->
<!-- wp:social-links -->
<ul class="wp-block-social-links"><!-- wp:social-link {"url":"https://social.example.com/acme","service":"instagram","label":"Acme on Instagram"} /--></ul>
<!-- /wp:social-links -->
```

## Test

On the front end, check that the search input has a `label` with a matching `for`, and that each social link contains a span with a name. With a screen reader, Tab to the field and to each icon: every one must be announced with a name, not as "link" or "edit text" alone.

## Applies to

Header, footer, 404 and search result patterns. Block comment attributes are JSON, so write the label as a fixed string there. An escaping function such as `esc_attr__()` turns quotes into HTML entities, which is wrong inside JSON. To translate a label, build the attributes in PHP and print them with `wp_json_encode()`.
