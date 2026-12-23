---
slug: performance-wp-cron-spawn-at-shutdown
title: "WP-Cron spawning moved to shutdown in WordPress 6.9"
type: change
status: released
wordpress:
  min: "6.9"
source: "https://make.wordpress.org/core/2025/11/18/wordpress-6-9-frontend-performance-field-guide/"
summary: "Before 6.9 the cron loopback request could add about a second to page generation; from 6.9 it starts at shutdown, and busy sites still move cron to a system job."
aliases: ["wp-cron TTFB", "DISABLE_WP_CRON", "system cron", "slow cron", "wp_cron shutdown", "spawn_cron", "cron system job"]
updated: 2026-12-20
---

## Why

A slow first byte on a site with scheduled events can come from WP-Cron itself. WordPress starts due events with a loopback request that is meant to be non-blocking, but the HTTP API did not always honour that, and a timeout of 0.01 seconds could take a full second. Before 6.9 the spawn ran on `wp_loaded`, so the HTML could not be sent while the request started. Core now registers the spawn on `shutdown`, unless `ALTERNATE_WP_CRON` is enabled, which keeps `wp_loaded`. The move lets the server send the page first. The change helps TTFB but does not make cron reliable: events still depend on visitors, and heavy callbacks still run inside a web request.

## Right

```bash
# wp-config.php: define( 'DISABLE_WP_CRON', true );
# crontab entry, every five minutes:
*/5 * * * * cd /var/www/html && wp cron event run --due-now --path=/var/www/html
```

## Test

Request a page that triggers due events and compare the time to first byte before and after the change, using several samples. After disabling the spawn, list the events with `wp cron event list`, wait one interval and confirm that the next run times moved forward without a web request.

## Applies to

WordPress 6.9 and later for the shutdown behaviour. The system job fits sites with steady traffic or long events; small sites with little traffic may prefer the default. Each environment needs its own scheduler entry, run as the user of the site because WP-CLI refuses to run as root, and a multisite network adds the `--network` flag to `wp cron event run`.
