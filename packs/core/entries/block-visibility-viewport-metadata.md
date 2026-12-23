---
slug: block-visibility-viewport-metadata
title: "Block visibility metadata: blockVisibility can be false or a viewport object"
type: change
status: released
topic: create-blocks
wordpress:
  min: "7.0"
source: "https://make.wordpress.org/core/2026/03/15/block-visibility-in-wordpress-7-0/"
summary: "Since WordPress 7.0 metadata.blockVisibility is either false (hidden everywhere, not rendered) or an object with a viewport map of mobile, tablet and desktop booleans (hidden by CSS, still in the DOM)."
fix: "Code that reads or writes blockVisibility must accept both forms; do not treat the value as a boolean."
aliases: ["blockVisibility", "hide block on mobile", "block visibility viewport", "metadata blockVisibility", "hide block per device", "responsive visibility"]
updated: 2026-12-20
---

## Why

WordPress 6.9 added `metadata.blockVisibility: false`, which keeps a block out of the rendered page entirely. WordPress 7.0 adds a second form: an object with a `viewport` key that maps `mobile`, `tablet` and `desktop` to booleans. A block hidden for one viewport is still rendered into the HTML and is hidden with generated CSS, so its content stays in the page source and in feeds. The nesting under `viewport` leaves room for other rules later. In 7.0 the three names map to fixed breakpoints; 7.1 lets a theme set them with `settings.viewport` in theme.json.

No opt-in in `block.json` is needed: the control is part of the block visibility support and works for every block. The risk is in code that parses or builds block markup on the server, for example a migration, an importer, a pattern generator or a filter on `parse_blocks`. Such code may assume that `blockVisibility` is a scalar and now receives an array. Do not use the viewport form to keep private content away from visitors, because only `false` stops the output.

## Right

```php
<?php
function acme_is_hidden_everywhere( array $block ) {
	$visibility = $block['attrs']['metadata']['blockVisibility'] ?? null;
	return false === $visibility;
}

function acme_hidden_on( array $block, $viewport ) {
	$visibility = $block['attrs']['metadata']['blockVisibility'] ?? null;
	return is_array( $visibility ) && isset( $visibility['viewport'][ $viewport ] ) && false === $visibility['viewport'][ $viewport ];
}
```

## Test

Parse a post with a paragraph whose block comment carries `{"metadata":{"blockVisibility":{"viewport":{"mobile":false}}}}` and another with `{"metadata":{"blockVisibility":false}}`. The first helper is true only for the second block, the second helper is true only for the first block with `mobile`.

## Applies to

Plugins and themes that read, transform or generate block markup on WordPress 7.0 and later. Older versions only know the `false` form.
