---
slug: pattern-starter-patterns-headers
title: "Starter pattern without the headers that mark it"
type: guide
status: released
wordpress:
  min: "6.2"
source: "https://developer.wordpress.org/themes/patterns/starter-patterns/"
summary: "A pattern becomes a starter page pattern with Block Types core/post-content plus Post Types, and a starter template pattern with Template Types; plain patterns never appear in those modals."
fix: "Add Block Types and Post Types for page starters, or Template Types for template starters."
aliases: ["Starter Pattern", "page template pattern", "core/post-content", "Template Types", "new page pattern", "Pattern Modal", "block patterns", "add patterns", "pattern files"]
updated: 2026-12-20
---

## Why

The modal that offers layouts when a new page is created lists only patterns that declare themselves for the post content. A pattern with only Title, Slug and Categories turns up in the inserter, not in that modal. For starter pages WordPress needs `Block Types: core/post-content` together with the post types it is for. Template starters need `Template Types`, such as `front-page` or `home`, and normally `Inserter: no`, because they hold whole templates with header and footer. Page patterns should not contain a site header or footer, because they are output as post content.

## Wrong

```php
<?php
/**
 * Title: About page
 * Slug: acme-theme/page-about
 * Categories: about
 */
```

## Right

```php
<?php
/**
 * Title: About page
 * Slug: acme-theme/page-about
 * Categories: about
 * Block Types: core/post-content
 * Post Types: page
 * Viewport Width: 1376
 */

// A template starter uses these headers instead:
// Title: Home template
// Slug: acme-theme/template-home
// Template Types: front-page, home
// Inserter: no
```

## Test

Create a new page under Pages and look for the pattern in the modal. For a template starter, add a new template in the Site Editor and look for it in the pattern list.

## Applies to

Themes that offer starting layouts. The `Template Types` header exists since WordPress 6.2, the `Post Types` header since 6.1.
