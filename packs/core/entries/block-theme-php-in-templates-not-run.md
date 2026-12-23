---
slug: block-theme-php-in-templates-not-run
title: "PHP in a block theme template is not run"
type: ai-mistake
status: released
wordpress:
  min: "6.0"
source: "https://developer.wordpress.org/themes/patterns/using-php-in-patterns/"
summary: "Files in templates/ and parts/ are read as block markup, so PHP in them never runs and shows in the page source. Put the PHP in a pattern file and call that pattern from the template."
fix: "Move the PHP into patterns/name.php with a Title and Slug header, then use a wp:pattern block with that slug in the template."
aliases: ["php in html template", "php in block theme template", "templates/*.html php", "php tag in block template", "dynamic content block theme", "echo in template part", "block theme php file", "template html php not working", "pattern in template", "php in template part", "get_theme_file_uri in template"]
updated: 2026-12-20
---

## Why

A classic theme template is a PHP file, so an AI writes `<?php ... ?>` into `templates/front-page.html` or `parts/footer.html` out of habit (the Wrong code is such a file). A block theme template is not included as PHP. WordPress reads the file with `file_get_contents()` and parses the text as block markup (`_build_block_template_result_from_file()` in `block-template-utils.php`). The PHP tags are never executed. A browser treats `<?php ... ?>` as a comment, so the code is not visible on the page but anyone can read it in the page source.

A pattern file is different. For a pattern in the `patterns` folder of the theme (supported since 6.0), core includes the file with output buffering when the pattern content is needed, so PHP in it runs. Reference the pattern from the template with a `wp:pattern` block that has the attribute `slug`, here `acme/logo`. The block renders nothing if the slug is not registered.

Use PHP in a pattern only for what a block cannot do, such as a theme file URL or a translation. For the site name, use the `core/site-title` block instead. The PHP runs when the pattern content is built, not while the page renders, so it has no page context; see `pattern-php-no-page-context`. A pattern file also needs its header, see `pattern-file-header-title-slug`.

In the editor the call is already resolved. The REST controller resolves `wp:pattern` blocks before it sends a template to the editor (`class-wp-rest-templates-controller.php`), so the editor works with the pattern's content, and what you save is that content. Later changes to the pattern file then do not reach a template that was saved.

## Wrong

```html
<?php $logo = get_theme_file_uri( 'assets/logo.svg' ); ?>
<!-- wp:image -->
<figure class="wp-block-image"><img src="<?php echo esc_url( $logo ); ?>" alt=""/></figure>
<!-- /wp:image -->
```

## Right

```html
<?php
/**
 * Title: Logo
 * Slug: acme/logo
 * Inserter: no
 *
 * File: patterns/logo.php. In templates/front-page.html call it with:
 * <!-- wp:pattern {"slug":"acme/logo"} /-->
 */
?>
<!-- wp:image -->
<figure class="wp-block-image"><img src="<?php echo esc_url( get_theme_file_uri( 'assets/logo.svg' ) ); ?>" alt="<?php echo esc_attr_x( 'Acme logo', 'Alt text', 'acme' ); ?>"/></figure>
<!-- /wp:image -->
```

## Test

Put the Wrong code in `templates/front-page.html` and open the page source of the front page: the text `<?php` is there and the image has no valid address. Move the code to `patterns/logo.php` as in Right and add a pattern block with the slug `acme/logo` to the template: the page source has no `<?php` and the image address is the theme file.

## Applies to

Block themes on WordPress 6.0 or later. Classic themes keep PHP templates.
