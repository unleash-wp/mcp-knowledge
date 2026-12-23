---
slug: esc-attr-on-url
title: "esc_attr() used on a URL in href, src or action"
type: ai-mistake
status: released
wordpress:
  min: "2.8"
source: "https://developer.wordpress.org/apis/security/escaping-data/"
summary: "esc_attr() encodes characters but does not check the protocol, so a javascript: address passes through into an href. esc_url() removes protocols that are not allowed."
fix: "Use esc_url() for every URL in href, src and action, and esc_url_raw() when the URL is stored or used in a request."
aliases: ["esc_attr href", "esc_url", "javascript: URL", "wrong escaping", "escaping context", "esc_attr URL", "escape output", "output safely", "xss", "user input in html"]
signals:
  - match: '(?<![\w-])href\s*=\s*[''"]\s*(?:<\?php\s+echo\s+|[''"]\s*\.\s*)esc_attr\s*\('
    class: context
    language: php
    condition: "Is the escaped value a URL placed in href, src or action rather than plain text?"
updated: 2026-12-20
---

## Why

Each output context has its own escaper. `esc_attr()` makes a value safe inside an attribute, but it does not look at what the value says. A link that is built from stored or user-supplied text can be `javascript:alert(1)`, and `esc_attr()` leaves that unchanged, so the script runs on click. `esc_url()` also checks the protocol against the allowed list and returns an empty string for the rest.

## Wrong

```php
<?php
$link = get_post_meta( get_the_ID(), 'acme_link', true );
echo '<a href="' . esc_attr( $link ) . '">' . esc_html__( 'Read more', 'acme' ) . '</a>';
```

## Right

```php
<?php
$link = get_post_meta( get_the_ID(), 'acme_link', true );
echo '<a href="' . esc_url( $link ) . '">' . esc_html__( 'Read more', 'acme' ) . '</a>';
```

## Test

Save `javascript:alert(1)` as the value of the meta field and open the page. With `esc_attr()` the markup contains `href="javascript:alert(1)"`. With `esc_url()` the attribute is empty.

## Applies to

URLs in `href`, `src` and `action`. A URL in a `data-` attribute that scripts read as text may use `esc_attr()`. A URL saved to the database or sent in a request needs `esc_url_raw()`, because `esc_url()` encodes `&` for HTML.
