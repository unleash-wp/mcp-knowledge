---
slug: php-date-and-strtotime-use-utc-not-site-time
title: "date(), strtotime() and time() use UTC in WordPress, not the time zone of the site"
type: ai-mistake
status: released
wordpress:
  min: "5.3"
source: "https://developer.wordpress.org/reference/functions/wp_date/"
summary: "WordPress sets the PHP default time zone to UTC, so date( 'H:i' ) shows UTC and strtotime( 'tomorrow' ) means UTC midnight; the site settings are not used."
fix: "Use wp_date() to show a time in the site time zone and wp_timezone() with DateTimeImmutable to calculate in it."
aliases: ["wp_date", "date vs wp_date", "strtotime timezone wordpress", "current_time timestamp", "date_i18n", "wp_timezone", "wrong time wordpress", "date_default_timezone_set"]
updated: 2026-12-20
---

## Why

Core calls `date_default_timezone_set( 'UTC' )` early in `wp-settings.php`, and plugins are expected to leave it alone. So PHP's `date()` and `strtotime()` work in UTC. A site in Berlin with the setting "Europe/Berlin" still shows the wrong hour with `date( 'H:i' )`, and "tomorrow" or "midnight" is computed for UTC. `wp_date()` (since 5.3) formats a Unix timestamp in the time zone from the site settings and translates month and day names. `wp_timezone()` returns that zone as an object for calculations. `date_i18n()` and `current_time( 'timestamp' )` mix a zone offset into the timestamp and are the old way, so the timestamp is no longer a real Unix time. Store timestamps as UTC, convert for display.

## Wrong

```php
<?php
$when  = strtotime( 'tomorrow 09:00' ); // 09:00 UTC.
echo esc_html( date( 'j F, H:i', $when ) );
```

## Right

```php
<?php
$tz   = wp_timezone();
$when = new DateTimeImmutable( 'tomorrow 09:00', $tz );
echo esc_html( wp_date( 'j F, H:i', $when->getTimestamp() ) );
```

## Test

Set the site time zone to one far from UTC and compare the output with a wall clock. The wrong code is off by the zone offset. In PHP, after `date_default_timezone_set( 'UTC' )`, `date( 'H:i', 0 )` prints 00:00 whatever the settings.

## Applies to

Plugin and theme code that shows or calculates dates on WordPress 5.3 and later.
