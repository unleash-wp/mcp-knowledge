---
slug: pattern-core-category-slugs
title: "Pattern category slug that WordPress does not register"
type: guide
status: released
wordpress:
  min: "5.5"
source: "https://developer.wordpress.org/themes/patterns/registering-patterns/"
summary: "Use only category slugs that core or your code registers; pricing and newsletter are not core categories, so register them with register_block_pattern_category() first."
fix: "Pick a core slug such as banner or call-to-action, or register a namespaced category on init."
aliases: ["pattern category", "register_block_pattern_category", "pricing category", "newsletter category", "Pattern Categories", "missing category", "block patterns", "add patterns", "pattern files"]
updated: 2026-12-20
---

## Why

A pattern can name any slug in its `Categories` header, but only registered categories get a tab in the inserter. Core registers a fixed set, among them `banner`, `buttons`, `columns`, `text`, `query`, `featured`, `call-to-action`, `team`, `testimonials`, `services`, `contact`, `about`, `portfolio`, `gallery`, `media`, `posts`, `footer` and `header`. Slugs such as `pricing` or `newsletter` look natural but are not in that list, so the pattern ends up with no category of its own. Register your own category with a namespaced slug and pass `label` and `description`. Do it on the `init` hook.

## Wrong

```php
<?php
/**
 * Title: Plans and prices
 * Slug: acme-theme/plans
 * Categories: pricing
 */
```

## Right

```php
<?php
add_action( 'init', function () {
	register_block_pattern_category(
		'acme-theme/pricing',
		array(
			'label'       => __( 'Pricing', 'acme-theme' ),
			'description' => __( 'Plans and price tables.', 'acme-theme' ),
		)
	);
} );

// In the pattern header: Categories: acme-theme/pricing
```

## Test

Open the inserter, switch to the Patterns tab and check that the category tab exists and lists the pattern.

## Applies to

Themes and plugins that ship patterns. Remove a core category with `unregister_block_pattern_category()`.
