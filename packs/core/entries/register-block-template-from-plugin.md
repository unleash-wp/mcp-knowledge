---
slug: register-block-template-from-plugin
title: "Shipping a template from a plugin with register_block_template()"
type: guide
status: released
wordpress:
  min: "6.7"
source: "https://developer.wordpress.org/reference/functions/register_block_template/"
summary: "register_block_template() adds a template to the site editor from a plugin, without writing a wp_template post; the name is plugin-slug//template-slug, lowercase, and a theme file with the same slug wins."
fix: "Call register_block_template( 'acme//landing', array( 'title' => ..., 'content' => ... ) ) on init instead of inserting wp_template posts on activation."
aliases: ["register_block_template", "plugin block template", "unregister_block_template", "wp_template from plugin", "template_no_prefix", "WP_Block_Templates_Registry", "site editor plugin template"]
updated: 2026-12-20
---

## Why

A plugin that needs a block template used to write a `wp_template` post on activation, or ask the site owner to copy a file into the theme. The post is user data: it stays after deactivation, it is not updated with the plugin. Since 6.7 `register_block_template()` keeps the template in memory for the request, with the plugin as its source. The first argument is `plugin-slug//template-slug`; it must be lowercase, with letters, digits, hyphens and underscores, and contain the double slash, or the call returns a `WP_Error` (`template_no_prefix`, `template_name_no_uppercase`) and reports `_doing_it_wrong`. Registering a name twice fails with `template_already_registered`. The arguments are `title`, `description`, `content` (block markup) and `post_types`. A registered template is listed in the site editor next to theme templates; if the active theme has a template file with the same slug, the theme file is used and the registered one is skipped, though its plugin name, title and description fill gaps. `unregister_block_template()` removes a registration, for example to replace another plugin's template.

## Wrong

```php
<?php
register_activation_hook(
	__FILE__,
	static function () {
		wp_insert_post(
			array(
				'post_type'    => 'wp_template',
				'post_name'    => 'landing',
				'post_status'  => 'publish',
				'post_content' => '<!-- wp:post-content /-->',
			)
		);
	}
);
```

## Right

```php
<?php
add_action(
	'init',
	static function () {
		register_block_template(
			'acme//landing',
			array(
				'title'       => __( 'Landing page', 'acme' ),
				'description' => __( 'A page without header and footer.', 'acme' ),
				'content'     => '<!-- wp:post-content /-->',
				'post_types'  => array( 'page' ),
			)
		);
	}
);
```

## Test

On WordPress 6.7 or later activate the plugin and open the site editor, then Templates. The right version lists "Landing page"; deactivate the plugin and it is gone. The wrong version leaves a post behind.

## Applies to

Plugins on WordPress 6.7 and later that add templates for pages or post types. Block themes ship their own files in `templates/`.
