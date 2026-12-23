---
slug: theme-security-pattern-output-escaping
title: "Theme pattern file that prints values without escaping"
type: ai-mistake
status: released
wordpress:
  min: "6.0"
source: "https://developer.wordpress.org/themes/patterns/registering-patterns/"
summary: "A file in the patterns folder of a block theme is PHP. WordPress runs it and uses its output as block markup, so a value echoed there without escaping reaches every page that uses the pattern."
fix: "Escape each value for the place where it is printed: esc_url() for src and href, esc_attr() in attributes, esc_html() or esc_html_e() in text."
aliases: ["patterns folder", "pattern php file", "block theme pattern echo", "get_theme_file_uri pattern", "esc_html_e pattern", "pattern escaping", "theme pattern xss", "patterns/*.php", "block pattern file"]
updated: 2026-12-20
---

## Why

A block theme can keep a pattern in `patterns/name.php`. The comment at the top holds the title and slug, and the rest of the file is run as PHP when the pattern content is needed. Whatever the file prints becomes block markup in the editor and on the front end. That makes a pattern a template: a tagline, an option, a URL or a translated string that is echoed as it is can carry a quote or a tag into the markup. Theme authors tend to treat patterns as static HTML, so escaping is the step that gets forgotten. Use the escaper that fits the place: `esc_url()` in `src` and `href`, `esc_attr()` in other attributes, `esc_html()` in text. For text that only needs translating, `esc_html_e()` and `esc_attr_e()` translate and escape in one call. Do not escape the whole file with one filter: block comments hold JSON, and double escaping breaks the block.

## Wrong

```php
<?php
/**
 * Title: Hero
 * Slug: acme/hero
 */
?>
<!-- wp:image -->
<figure class="wp-block-image"><img src="<?php echo get_theme_file_uri( 'assets/hero.jpg' ); ?>" alt="<?php echo get_theme_mod( 'acme_tagline', '' ); ?>"/></figure>
<!-- /wp:image -->
<!-- wp:paragraph -->
<p><?php echo get_option( 'acme_headline', '' ); ?></p>
<!-- /wp:paragraph -->
```

## Right

```php
<?php
/**
 * Title: Hero
 * Slug: acme/hero
 */
?>
<!-- wp:image -->
<figure class="wp-block-image"><img src="<?php echo esc_url( get_theme_file_uri( 'assets/hero.jpg' ) ); ?>" alt="<?php echo esc_attr( get_theme_mod( 'acme_tagline', '' ) ); ?>"/></figure>
<!-- /wp:image -->
<!-- wp:paragraph -->
<p><?php echo esc_html( get_option( 'acme_headline', '' ) ); ?></p>
<!-- /wp:paragraph -->
```

## Test

Set the theme mod `acme_tagline` to `x" y` (for example with `wp theme mod set acme_tagline 'x" y'`; the core tagline setting is escaped when it is saved, so it does not show the problem) and insert the pattern. In the wrong version the alt attribute ends after `x`. In the right version the quote shows as `&quot;` and the image keeps its alt text.

## Applies to

Every PHP file in `patterns/` of a block theme, and the same rule for `parts/` and templates that run PHP in a classic or hybrid theme. Patterns from the pattern directory are plain HTML and need no escaping.
