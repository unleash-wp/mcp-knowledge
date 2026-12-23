---
slug: block-theme-enqueue-block-style
title: "CSS for one block: wp_enqueue_block_style instead of a global enqueue"
type: ai-mistake
status: released
wordpress:
  min: "5.9"
source: "https://developer.wordpress.org/reference/functions/wp_enqueue_block_style/"
summary: "A block theme loads CSS for a single block with wp_enqueue_block_style(). The file is added only when that block renders and also reaches the editor, while wp_enqueue_style adds it to every page."
fix: "Call wp_enqueue_block_style( 'core/button', array( 'handle' => ..., 'src' => ... ) ) instead of wp_enqueue_style on wp_enqueue_scripts."
aliases: ["block specific css", "per block stylesheet", "load css only when block is used", "wp_enqueue_block_style", "should_load_block_assets_on_demand", "core/button css file", "block styles on demand block theme"]
updated: 2026-12-20
---

## Why

An AI adds one large stylesheet with `wp_enqueue_style()` on `wp_enqueue_scripts`, even when the rules only style the Button or Query block. That file then loads on every page.

`wp_enqueue_block_style()` takes the block name and the same arguments as `wp_register_style()` (`handle`, `src`, `deps`, `ver`, `media`). When the site loads block assets on demand, core enqueues the file from the `render_block` filter, once the named block renders. Block themes turn this on by default in `_add_default_theme_supports()` (`theme.php`). Otherwise the style is enqueued on `wp_enqueue_scripts`. The function also hooks `enqueue_block_assets`, so the editor receives the same CSS. For classic themes, see `performance-classic-theme-block-styles-on-demand`.

Pass the block name with its namespace, like `core/button`. The optional `path` argument is the absolute path to the file. Core uses it in two ways: it looks for a `-rtl.css` file next to it, and `wp_maybe_inline_styles()` (`script-loader.php`) may write a small file straight into the page as an inline style instead of a link. That saves a request; the total size of inlined files is limited, 40000 bytes by default, and the filter `styles_inline_size_limit` changes it. Pass `path` for small files. Do not use this function for CSS that styles the whole page; use `theme.json` or the main stylesheet.

## Wrong

```php
<?php
add_action(
	'wp_enqueue_scripts',
	function () {
		wp_enqueue_style( 'acme-button', get_theme_file_uri( 'assets/button.css' ) );
	}
);
```

## Right

```php
<?php
add_action(
	'init',
	function () {
		wp_enqueue_block_style(
			'core/button',
			array(
				'handle' => 'acme-button',
				'src'    => get_theme_file_uri( 'assets/button.css' ),
				'path'   => get_theme_file_path( 'assets/button.css' ),
			)
		);
	}
);
```

## Test

Open a page without a Button block: the page source has no `acme-button` link and no style with the id `acme-button-inline-css`. Open a page with a Button block: the page source has either the link or an inline style with that id. With the Wrong code, the link is on every page, also without a Button block. Edit the page in the editor and check that the button shows the style.

## Applies to

Block themes and plugins that style a core or custom block; WordPress 5.9 or later.
