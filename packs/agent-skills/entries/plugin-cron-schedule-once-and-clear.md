---
slug: plugin-cron-schedule-once-and-clear
title: "Cron event scheduled on every request"
type: guide
status: released
wordpress:
  min: "2.1"
source: "https://developer.wordpress.org/plugins/cron/scheduling-wp-cron-events/"
summary: "wp_schedule_event() does not look for an existing event, so guard it with wp_next_scheduled(), schedule it on activation, and clear it with wp_clear_scheduled_hook() on deactivation."
fix: "Check wp_next_scheduled() before scheduling, and remove the event on deactivation."
aliases: ["wp_schedule_event", "wp_next_scheduled", "wp_clear_scheduled_hook", "duplicate cron", "WP-Cron", "scheduled task"]
updated: 2026-12-20
---

## Why

Scheduling on `init` without a check queues a new recurring event on every page load, and the same job then runs many times per interval. The events stay in the cron option after the plugin is deactivated, where they point at code that no longer exists. WP-Cron also depends on traffic and can be switched off with `DISABLE_WP_CRON`, so a job may run late or in a burst and has to be safe to run twice. A manual way to start it helps with debugging.

## Wrong

```php
<?php
add_action( 'init', function () {
	wp_schedule_event( time(), 'hourly', 'acme_sync' );
} );
```

## Right

```php
<?php
register_activation_hook( __FILE__, function () {
	if ( ! wp_next_scheduled( 'acme_sync' ) ) {
		wp_schedule_event( time(), 'hourly', 'acme_sync' );
	}
} );
register_deactivation_hook( __FILE__, function () {
	wp_clear_scheduled_hook( 'acme_sync' );
} );
add_action( 'acme_sync', 'acme_run_sync' );
```

## Test

Load several pages, then list the scheduled events and expect exactly one `acme_sync`. Deactivate the plugin and expect none.

## Applies to

Plugins that run recurring work. Hosts that call `wp-cron.php` from a system cron still use the same event list.
