---
slug: security-release-6-9-2-7-1-5-interactivity-context-and-bind
title: "Interactivity API: store namespace and URL values bound to attributes"
type: ai-mistake
status: released
wordpress:
  min: "6.5"
source: "https://wordpress.org/news/2026/11/wordpress-7-1-5-release/"
summary: "Releases 6.9.2, 7.1.4 and 7.1.5 fixed stored XSS and a denial of service in the Interactivity API, among them the store namespace that wp_interactivity_data_wp_context() printed. Build the directive with that helper, and check values before they reach state."
fix: "Print context with wp_interactivity_data_wp_context() and a fixed namespace; put values into state with wp_interactivity_state() after they are validated, URLs through esc_url_raw()."
aliases: ["data-wp-bind", "wp_interactivity_state", "interactivity api xss", "store namespace", "data-wp-interactive", "interactivity security"]
updated: 2026-12-20
---

## Why

The Interactivity API reads JSON from attributes such as `data-wp-context` and binds values to element attributes with `data-wp-bind`. Several fixes in 6.9.2, 7.1.4 and 7.1.5 were about text that reached these places unescaped, including the store namespace in `wp_interactivity_data_wp_context()`; in 7.2 that helper encodes the JSON with the flags that keep tags, quotes, apostrophes and ampersands out, and runs `esc_attr()` on the namespace. Hand written JSON attributes are covered in the entry on context printed from `json_encode()`; this entry is about the namespace and about URLs. Use a fixed namespace, never a request value. For state and context, `wp_interactivity_state()` takes values that the server has already checked. A link that a directive binds to `href` must be a safe URL, because the client writes the value as it is and the browser follows it. Use `esc_url_raw()`: `esc_url()` is for HTML output and turns `&` into `&#038;`, which the client would put into the link text literally and break links with several parameters. For a destination that comes from the request, pass it through `wp_validate_redirect()` first: it needs the original value to fall back to your own URL.

## Wrong

```php
<?php
$ns      = $_GET['ns'] ?? 'acme/cart';
$context = array( 'link' => $_GET['next'] ?? '' );
echo '<div ' . wp_interactivity_data_wp_context( $context, $ns ) . '>';
```

## Right

```php
<?php
$next    = wp_unslash( $_GET['next'] ?? '' );
$next    = is_string( $next ) && '' !== $next ? $next : home_url( '/' );
$next    = esc_url_raw( wp_validate_redirect( $next, home_url( '/' ) ) );
$context = array( 'link' => $next );
echo '<div data-wp-interactive="acme/cart" ' . wp_interactivity_data_wp_context( $context, 'acme/cart' ) . '>';
```

## Test

Open the page with `next` set to a `javascript:` value and to a link of another site, then to `/shop/?a=1&b=2` on your own site. The wrong version passes all three on. The right version falls back to the home URL for the first two and keeps the third with a plain `&`.

## Applies to

PHP that prints `data-wp-*` attributes or sets state for the Interactivity API (6.5 and later). Core blocks that use the API were fixed in the releases named above.
