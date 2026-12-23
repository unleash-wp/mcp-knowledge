---
slug: performance-classic-theme-block-styles-on-demand
title: "Block styles on demand in classic themes since WordPress 6.9"
type: change
status: released
wordpress:
  min: "6.9"
source: "https://make.wordpress.org/core/2025/11/18/wordpress-6-9-frontend-performance-field-guide/"
summary: "Since 6.9 classic themes load block styles on demand and core hoists late-enqueued stylesheets into the head, so enqueue styles where they are used."
aliases: ["should_load_separate_core_block_assets", "classic theme CSS", "wp-block-library", "CSS on demand", "load block styles", "late enqueue", "template enhancement output buffer"]
updated: 2026-12-20
---

## Why

Before 6.9 a classic theme printed the whole `wp-block-library` stylesheet, about 120 KB minified, because the head is printed before the blocks are rendered. The workaround of enabling separate block assets printed the styles in the footer and caused a flash of unstyled content. In 6.9 the template output is buffered, styles that are enqueued while rendering are moved into the head, and block styles load only for blocks on the page. The field guide measured the default themes at roughly 30 to 65 percent less CSS on the sample page. The inline style limit also rose from 20 KB to 40 KB, so more small stylesheets are inlined.

The price is the output buffer, which can raise the time to first byte. A site that needs the old behaviour can return false from the `should_load_separate_core_block_assets` filter.

Profiling a classic theme on 6.9 therefore starts from a smaller baseline, and plugin code no longer needs to enqueue everything early to avoid the footer flash.

## Right

```php
<?php
// Enqueue next to the output; core moves the stylesheet to the head on 6.9 and later.
function acme_render_banner( $attributes ) {
	wp_enqueue_style( 'acme-banner' );
	return '<div class="acme-banner">' . esc_html( $attributes['text'] ) . '</div>';
}
```

## Test

Open a page without the block on a classic theme and confirm that the stylesheet is absent. Add the block and confirm that the stylesheet appears in the head and not in the footer. Compare the CSS size against the same page on WordPress 6.8.

## Applies to

Classic themes on WordPress 6.9 and later, and plugins that render blocks or shortcodes there. Block themes already loaded block styles on demand. The behaviour relies on the template enhancement output buffer, so custom setups that bypass it behave as before.
