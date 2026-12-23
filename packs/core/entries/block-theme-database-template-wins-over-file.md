---
slug: block-theme-database-template-wins-over-file
title: "A template file you changed has no effect after the site was edited"
type: guide
status: released
wordpress:
  min: "5.9"
source: "https://developer.wordpress.org/themes/templates/introduction-to-templates/"
summary: "A template or template part saved in the Site Editor is stored in the database and replaces the theme file with the same slug, so editing the HTML file changes nothing on that site."
fix: "Check the template source with get_block_template(); remove the saved wp_template post, then the theme file is used again."
aliases: ["template file edit has no effect", "template change does not show up", "templates html ignored", "Site Editor customized template", "wp_template post", "template part edit not visible", "has_theme_file", "template source custom"]
updated: 2026-12-20
---

## Why

Core builds the list of templates in `get_block_templates()` (`block-template-utils.php`). It first queries saved `wp_template` or `wp_template_part` posts for the active theme. Then it adds the theme files for every slug that was not found there, because the query sets `slug__not_in` to the slugs already saved. A customized template therefore hides the file with the same slug.

An AI that edits `templates/single.html` and sees no change on a site that was already edited in the Site Editor should not conclude that the file is not read. The result object tells it: `source` is `custom` for a saved template and `theme` for the file, and `has_theme_file` is true when a file exists. This is the same effect that `theme-user-customizations-override-theme-json` describes for styles.

The saved copy is a post of type `wp_template` (or `wp_template_part`). Once that post is gone, the file is used again. To get there, clear the customization in the Site Editor, or delete the post, for example with `wp post delete <id> --force` (find the id with `wp post list --post_type=wp_template`). The changes the site owner made are lost for good, so do this on a test site or after asking. Do not delete theme files to force it.

## Right

```php
<?php
add_action(
	'init',
	function () {
		$template = get_block_template( get_stylesheet() . '//single' );

		if ( $template && 'custom' === $template->source ) {
			// Saved in the database: the file templates/single.html is ignored.
			error_log( 'single is customized, has file: ' . var_export( $template->has_theme_file, true ) );
		}
	}
);
```

## Test

Edit and save the Single template in the Site Editor, then change `templates/single.html` and reload: the front end does not change. The log says `single is customized, has file: true`. After the saved `wp_template` post for single is deleted, the log has no line and the front end shows the file again.

## Applies to

Templates and template parts of block themes. For a plugin that must always control a template, see `register-block-template-from-plugin`.
