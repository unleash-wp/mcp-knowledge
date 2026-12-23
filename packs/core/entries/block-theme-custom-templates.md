---
slug: block-theme-custom-templates
title: "Custom templates need a customTemplates entry for title and post types"
type: guide
status: released
wordpress:
  min: "5.9"
source: "https://developer.wordpress.org/themes/global-settings-and-styles/custom-templates/"
summary: "A template file with a name outside the default list, like templates/landing.html, is shown with its slug as title. Add it to customTemplates in theme.json to set the title and the post types."
fix: "Add { name, title, postTypes } to customTemplates in theme.json; without postTypes it applies to pages only."
aliases: ["customTemplates", "custom template", "page template block theme", "templates/landing.html", "template name theme.json", "template postTypes", "wp:template name", "Template Name block theme"]
updated: 2026-12-20
---

## Why

A classic theme names a page template with a comment `Template Name:` in a PHP file, and such a file still works as a page template in a block theme. A template for the block editor is an HTML file instead. Any `.html` file in `templates/` whose slug is not a default template type, for example `landing.html`, is a custom template. Core builds its title from the slug until `theme.json` says otherwise (`_build_block_template_result_from_file()`).

The `customTemplates` list gives each template a `name`, which is the file name without `.html`, a `title`, and `postTypes`. Core reads it in `WP_Theme_JSON::get_custom_templates()`. When `postTypes` is left out, the value is `page`. When no `customTemplates` entry exists at all, the template is not tied to a post type, and `get_block_templates()` offers it for every post type as long as it is not a default template.

The example uses schema `"version": 3`, which needs 6.6 or later; on 5.9 to 6.5 write `"version": 2`.

## Right

```json
{
	"version": 3,
	"customTemplates": [
		{
			"name": "landing",
			"title": "Landing page",
			"postTypes": [ "page", "post" ]
		}
	]
}
```

## Test

Add `templates/landing.html` and the entry above. Edit a page: the template list shows "Landing page". Remove `post` from `postTypes` and check that the template no longer appears for posts.

## Applies to

Block themes. A plugin that adds a template uses `register-block-template-from-plugin`.
