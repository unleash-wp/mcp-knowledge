---
slug: pattern-translate-and-escape-text
title: "Pattern text that is neither translatable nor escaped"
type: guide
status: released
wordpress:
  min: "6.0"
source: "https://developer.wordpress.org/themes/patterns/using-php-in-patterns/"
summary: "Wrap visible text in a pattern file in esc_html_e() or esc_html__() with the theme text domain so it can be translated and is escaped."
fix: "Replace plain text with esc_html_e( 'Text', 'text-domain' ) and use esc_attr_e() inside attribute values."
aliases: ["pattern translation", "esc_html_e Pattern", "Text Domain Pattern", "Pattern i18n", "localize pattern", "translatable pattern", "translatable", "localization", "internationalization"]
updated: 2026-12-20
---

## Why

Text in templates and template parts cannot be translated, because those files are HTML. A pattern file is PHP, so it is the place to make theme text translatable. Plain words stay in English for every site language. The unescaped `_e()` is translatable but prints the translation as it is. `esc_html_e()` does both jobs in one call. The text domain must match the one in the theme header, or the translation is not found. For text in a block attribute, such as an image alt text, use `esc_attr__()`, and wrap URLs in `esc_url()`.

## Wrong

```php
<!-- wp:heading -->
<h2 class="wp-block-heading">Our services</h2>
<!-- /wp:heading -->
```

## Right

```php
<!-- wp:heading -->
<h2 class="wp-block-heading"><?php esc_html_e( 'Our services', 'acme-theme' ); ?></h2>
<!-- /wp:heading -->
```

## Test

Switch the site language to one with a translation file and open the pattern: the heading must change. Scan the file for visible text that sits outside a translation function.

## Applies to

Pattern files that ship with a theme or plugin. User-created patterns stored in the database are not translated this way.
