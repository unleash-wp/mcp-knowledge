---
slug: classic-theme-enqueue-styles-scripts
title: "Classic theme loads CSS and JavaScript with a tag in header.php instead of wp_enqueue_scripts"
type: ai-mistake
status: released
wordpress:
  min: "6.3"
source: "https://developer.wordpress.org/themes/classic-themes/basics/including-css-javascript/"
summary: "A link or script tag written into header.php or footer.php skips dependencies, versions, translations and conditions; assets belong in a function on wp_enqueue_scripts that uses wp_enqueue_style() and wp_enqueue_script()."
fix: "Hook a function to wp_enqueue_scripts and enqueue get_stylesheet_uri() and your scripts with a version; never print the tags yourself."
aliases: ["wp_enqueue_scripts", "wp_enqueue_style", "wp_enqueue_script", "get_stylesheet_uri", "get_theme_file_uri", "script in header.php", "link rel stylesheet theme", "theme version cache", "in_footer"]
updated: 2026-12-20
---

## Why

Core builds the list of assets during `wp_enqueue_scripts`, which runs first inside `wp_head()` when the conditional tags such as `is_page()` already work. Enqueued files are printed once, in order of their dependencies, with a `?ver=` value that changes when the theme changes. A tag in a template is printed on every request, twice if a plugin loads the same file, cannot be removed by a child theme, and misses `wp_set_script_translations()`, `wp_add_inline_script()` and the loading strategies. A path such as `href="style.css"` also breaks on pages with a different URL depth.

Use `get_theme_file_uri()` for files in the theme: it finds the file in a child theme first and falls back to the parent. Give scripts `array( 'strategy' => 'defer', 'in_footer' => true )` through the arguments array, not a hard-coded attribute. Take the version from `wp_get_theme()->get( 'Version' )` so browsers fetch the new file after an update.

## Wrong

```php
<?php
// header.php
?>
<link rel="stylesheet" href="<?php echo get_stylesheet_uri(); ?>">
<script src="<?php echo get_template_directory_uri(); ?>/js/menu.js"></script>
```

## Right

```php
<?php
add_action(
	'wp_enqueue_scripts',
	function () {
		$version = wp_get_theme()->get( 'Version' );
		wp_enqueue_style( 'acme-style', get_stylesheet_uri(), array(), $version );
		wp_enqueue_script(
			'acme-menu',
			get_theme_file_uri( 'js/menu.js' ),
			array(),
			$version,
			array(
				'strategy'  => 'defer',
				'in_footer' => true,
			)
		);
	}
);
```

## Test

Remove the tags from `header.php`, add the function and reload: both files appear once in the source with `ver=` set. Activate a child theme that dequeues `acme-menu` and check that it is gone.

## Applies to

Classic themes on WordPress 6.3 and later. The `strategy` argument needs 6.3 and `get_theme_file_uri()` needs 4.7; on older versions pass `true` as the last argument for a footer script.
