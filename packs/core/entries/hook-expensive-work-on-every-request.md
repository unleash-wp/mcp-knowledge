---
slug: hook-expensive-work-on-every-request
title: "Queries and remote calls on init or plugins_loaded run on every request"
type: ai-mistake
status: released
wordpress: {}
source: "https://developer.wordpress.org/plugins/hooks/"
summary: "init and plugins_loaded run for front end pages, admin, REST, AJAX and cron alike; a database query or HTTP call there slows every one of them. template_redirect runs on the front end only."
fix: "Do the work only when its result is needed, on a narrower hook or behind a condition, and cache expensive results in a transient or the object cache."
aliases: ["plugin slow init", "slow hook callback", "hook runs on every request", "remote request on init", "wp_remote_get init", "cache in hook", "performance init hook", "get_option autoload slow"]
updated: 2026-12-20
---

## Why

`init` is fired from `wp-settings.php` for every request that loads WordPress: pages, the dashboard, `admin-ajax.php`, REST calls and WP-Cron. A callback there that runs `WP_Query`, reads a large option, or calls `wp_remote_get()` adds its cost to all of them, and a remote call can hold every page while the other server answers. `template_redirect` runs only for front end page requests, but on every page view. `wp` also fires on the post and media list screens of the admin. Filters such as `the_content` run for each post in a list. Register on the hook closest to the use, return early with a cheap test (request type, screen, post type), and keep results in a transient (`set_transient()`) or `wp_cache_set()`. Registering post types, taxonomies and shortcodes on `init` is fine: it should only register, not query.

## Wrong

```php
<?php
add_action( 'init', function () {
	$response = wp_remote_get( 'https://api.example.org/rates' ); // On every request.
	update_option( 'acme_rates', json_decode( wp_remote_retrieve_body( $response ), true ) );
} );
```

## Right

```php
<?php
function acme_get_rates() {
	$rates = get_transient( 'acme_rates' );
	if ( false === $rates ) {
		$response = wp_remote_get( 'https://api.example.org/rates', array( 'timeout' => 5 ) );
		$rates    = is_wp_error( $response ) ? array() : (array) json_decode( wp_remote_retrieve_body( $response ), true );
		set_transient( 'acme_rates', $rates, HOUR_IN_SECONDS );
	}
	return $rates;
}
```

## Test

Load three different pages with Query Monitor or `SAVEQUERIES`. The wrong code shows the same remote call on each; the right one shows one per hour.

## Applies to

All callbacks on early or frequent hooks, in plugins and themes.
