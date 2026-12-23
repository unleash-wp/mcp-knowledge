---
slug: ai-client-composer-package-conflict
title: "Bundling wordpress/php-ai-client with Composer on WordPress 7.0"
type: ai-mistake
status: released
wordpress:
  min: "7.0"
source: "https://make.wordpress.org/core/2026/03/24/introducing-the-ai-client-in-wordpress-7-0/"
summary: "WordPress 7.0 loads the PHP AI Client and its dependencies itself, so a plugin that also autoloads wordpress/php-ai-client from its own vendor folder defines the same classes twice; the call is wp_ai_client_prompt(), not AI_Client::prompt()."
fix: "Require WordPress 7.0 and drop the Composer packages, or load the vendor autoloader only when wp_get_wp_version() is below 7.0; call wp_ai_client_prompt()."
aliases: ["php-ai-client", "wp-ai-client", "AI_Client::prompt", "cannot redeclare class AiClient", "composer autoload ai client", "wordpress/wp-ai-client", "duplicate class ai client", "ai client migration"]
updated: 2026-12-20
---

## Why

Before 7.0 a plugin that wanted AI features bundled `wordpress/php-ai-client` (and `wordpress/wp-ai-client`) through Composer and called `AI_Client::prompt()`. From 7.0 core includes the PHP AI Client and its dependencies and offers `wp_ai_client_prompt()`. If the plugin's own autoloader loads the same classes as well, the site can fail with a duplicate class error, depending on which copy loads first. Composer loads all packages at once, so the check has to wrap the whole autoloader.

If the plugin needs 7.0 anyway, raise `Requires at least` and remove the packages. The `wp-ai-client` package is the exception when the plugin uses its REST routes or its JavaScript API: on 7.0 and later it switches off its own PHP part and keeps those, so it can stay loaded without a condition. Credentials are not the plugin's job: keys are kept in the Connectors screen.

## Wrong

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

// AI_Client comes from the wordpress/wp-ai-client package.
$text = AI_Client::prompt( 'Summarize this post.' )->generate_text();
```

## Right

```php
<?php
// Only needed while the plugin still supports WordPress below 7.0.
if ( ! function_exists( 'wp_get_wp_version' ) || version_compare( wp_get_wp_version(), '7.0', '<' ) ) {
	require_once __DIR__ . '/vendor/autoload.php';
}

$text = wp_ai_client_prompt( 'Summarize this post.' )->generate_text();
```

## Test

Activate the plugin on 7.0 with a vendor folder that contains `wordpress/php-ai-client`: with the first version a duplicate class error can appear, with the second the site loads and `$text` holds the answer or a `WP_Error`. On 6.9 the second version still needs a fallback for `wp_ai_client_prompt()`, which does not exist there.

## Applies to

Plugins that bundle the AI client packages and run on WordPress 7.0 and later. Prompt building is covered in the entry on sending a prompt.
