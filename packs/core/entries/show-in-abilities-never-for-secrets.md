---
slug: show-in-abilities-never-for-secrets
title: "Exposing settings or post types to abilities with show_in_abilities"
type: security
status: released
wordpress:
  min: "7.2"
source: "https://developer.wordpress.org/reference/functions/register_setting/"
summary: "WordPress 7.2 lets core abilities read every setting and post type that sets show_in_abilities, and those abilities are public for REST and MCP clients, so a key, token or private record exposed this way reaches AI agents."
fix: "Leave show_in_abilities off, its default, for anything secret or private; set it to true only on settings and post types an agent may read."
aliases: ["show_in_abilities", "core/settings-get", "core/content-query", "core/users-query", "expose setting to ai agent", "abilities api settings leak", "mcp reads options", "register_setting abilities"]
signals:
  - match: '\bregister_setting\s*\([^;]{0,400}?(?:key|token|secret|password)[^;]{0,400}?[''"]show_in_abilities[''"]\s*=>\s*true'
    class: context
    language: php
    condition: "the setting holds a credential and not a harmless value whose name only contains the word"
updated: 2026-12-20
---

## Why

WordPress 7.2 registers the read-only abilities `core/settings-get`, `core/content-query` and `core/users-query`. They are flagged public, so REST clients and the MCP adapter can list and run them. A setting appears in `core/settings-get` only when it is registered with `show_in_abilities => true`, and a post type appears in `core/content-query` only with the same argument on `register_post_type()`. Both default to `false`, and core turns it on for its own harmless settings. The permission check is real: `core/settings-get` needs `manage_options` and `core/content-query` needs a logged-in user who may read the posts. But the person behind that permission is often an agent working for an administrator, and everything the ability returns goes into the model's context and the agent's logs. A setting holding an API key, a webhook secret or a license token must not be offered there, and a post type with private records should not either. The decision is per setting and per post type, so mark them one by one instead of copying one array of arguments to all of them.

## Wrong

```php
<?php
register_setting(
	'acme_options',
	'acme_api_key',
	array(
		'type'              => 'string',
		'show_in_rest'      => false,
		'show_in_abilities' => true,
	)
);
```

## Right

```php
<?php
register_setting(
	'acme_options',
	'acme_api_key',
	array(
		'type'              => 'string',
		'show_in_rest'      => false,
		'show_in_abilities' => false,
	)
);

register_setting(
	'acme_options',
	'acme_tagline_style',
	array(
		'type'              => 'string',
		'show_in_abilities' => true,
	)
);
```

## Test

On WordPress 7.2 run `wp_get_ability( 'core/settings-get' )->execute( array() )` as an administrator and read the keys of the result. Only settings that you flagged appear, and the wrong version lists `acme_api_key`.

## Applies to

`register_setting()` and `register_post_type()` on WordPress 7.2 and later; settings of other plugins that you flag are visible to the same abilities. The abilities read data only, and the exposure flag does not replace capability checks inside your own code.
