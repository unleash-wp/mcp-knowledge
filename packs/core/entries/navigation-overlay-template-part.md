---
slug: navigation-overlay-template-part
title: "Navigation overlays: template part area navigation-overlay and overlay patterns"
type: change
status: released
topic: templates-and-fonts
wordpress:
  min: "7.0"
source: "https://make.wordpress.org/core/2026/03/04/customisable-navigation-overlays-in-wordpress-7-0/"
summary: "A mobile menu overlay is a template part with the area navigation-overlay, registered in theme.json templateParts; patterns for it use the block type core/template-part/navigation-overlay, and the Navigation block references it by slug in its overlay attribute."
fix: "Register the part with area navigation-overlay in theme.json, put its file in parts/, and reference the slug without a theme prefix."
aliases: ["navigation overlay", "navigation-overlay-close", "mobile menu overlay", "hamburger menu template part", "templateParts area", "core/template-part/navigation-overlay", "overlay attribute navigation"]
updated: 2026-12-20
---

## Why

Until 7.0 the mobile overlay of the Navigation block had fixed markup. Now it can be a template part built from blocks, with a Navigation Overlay Close block (`navigation-overlay-close`) for the close button. If the part has no close block, WordPress adds a fallback close button on the front end.

The part must be listed in `theme.json` under `templateParts` with `area` set to `navigation-overlay`. Without that entry it gets the uncategorized area and the Navigation block does not treat it as an overlay. The file is `parts/{name}.html` and `name` must match. Overlay parts are left out of the general inserter on purpose.

Design variants are patterns registered with `register_block_pattern()` and `blockTypes` set to `core/template-part/navigation-overlay`; they only show when an overlay is edited and replace the overlay content when chosen. A theme can also pre-select an overlay in the markup with `{"overlay":"my-custom-overlay"}` on the Navigation block. Use the slug only, because WordPress plans to keep template parts across theme switches and a theme prefix would break that. Today overlays belong to the active theme, are always full screen, and are meant for the Navigation block only, not as a general popup.

## Right

```php
<?php
register_block_pattern(
	'acme/navigation-overlay-default',
	array(
		'title'      => __( 'Default overlay', 'acme' ),
		'categories' => array( 'navigation' ),
		'blockTypes' => array( 'core/template-part/navigation-overlay' ),
		'content'    => '<!-- wp:group {"layout":{"type":"flex","orientation":"vertical"}} --><div class="wp-block-group"><!-- wp:navigation-overlay-close /--><!-- wp:navigation /--></div><!-- /wp:group -->',
	)
);
```

## Test

Add `{ "area": "navigation-overlay", "name": "acme-overlay", "title": "Acme overlay" }` to `templateParts`, create `parts/acme-overlay.html`, and open a Navigation block in the Site Editor on 7.0: the overlay is listed in its controls. Without the theme.json entry the part is not offered as an overlay.

## Applies to

Block themes on WordPress 7.0 and later that want to offer or pre-set mobile menu designs.
