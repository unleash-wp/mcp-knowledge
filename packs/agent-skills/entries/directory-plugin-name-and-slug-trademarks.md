---
slug: directory-plugin-name-and-slug-trademarks
title: "Plugin name or slug that starts with someone else's brand"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/"
summary: "A plugin slug may not begin with another product's name unless you own it, so put the brand after a connecting word such as for."
fix: "Rename to an original name followed by for and the product, and derive the slug from it."
aliases: ["Guideline 17", "brand name in slug", "woocommerce- Slug", "Trademark Check", "plugin name rejected", "for WooCommerce", "reserved slug", "naming rules"]
updated: 2026-12-20
---

## Why

Guideline 17 prohibits trademarks or other projects as the sole or initial term of a plugin slug unless proof of legal ownership or representation can be confirmed, and the same applies to the name. A slug is not allowed to begin with another product's term, because users may believe the vendor built the plugin. The guideline's own example is that only employees of a company should use its brand as the first words and everyone else should use a form like "Dancing Sloths for Superbox". Original branding is recommended.

Plugin Check has a static trademark check that reads the slug and the name and compares them with a list of terms. Some terms, such as WordPress, are not allowed anywhere in the slug, and others only at the start. A name cannot be reserved for later either, because guideline 16 requires a complete plugin at submission.

In practice a name such as `WooCommerce Pricing Rates` with the slug `woocommerce-pricing-rates` starts with another project's brand and is refused. A form such as `Acme Pricing Rates for WooCommerce` with the slug `acme-pricing-rates-for-woocommerce` starts with the author's own term and names the product after a connecting word.

## Wrong

```php
<?php
/**
 * Plugin Name: WooCommerce Pricing Rates
 */
```

## Right

```php
<?php
/**
 * Plugin Name: Acme Pricing Rates for WooCommerce
 */
```

## Test

Run Plugin Check on the package and read the trademark findings for the slug and the name. Compare the readme name with the plugin header name, because both are checked.

## Applies to

New submissions and renames on WordPress.org. This entry shows the rule of the guideline and is not a list of protected terms; the list lives in the Plugin Check source and changes over time.
