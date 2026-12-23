---
slug: wpcli-cron-run-single-event
title: "Running every cron event to debug one"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/cli/commands/cron/event/run/"
summary: "List the scheduled events and run the one under test by hook name, instead of running all events or only the due ones blindly."
aliases: ["wp cron event run", "wp cron event list", "--due-now", "test cron event", "debug cron", "scheduled event", "doing_cron"]
updated: 2026-12-20
---

## Why

Scheduled events can send mail, charge customers, call external services or rebuild large caches. Running all of them to test one means running side effects nobody asked for. `wp cron event run` accepts hook names, `--due-now` for events due right now, `--exclude` to leave hooks out and `--all` for everything. `--due-now` respects the `doing_cron` transient to avoid overlapping runs, while a run by hook name does not become safer because of it.

On multisite, `--network` runs across all sites, so a debugging run needs the `--url` of the one site. Check the hooks first, because an event may be scheduled on the wrong site or have no next run at all.

## Right

```bash
wp cron event list --fields=hook,next_run_relative,recurrence
wp cron event run acme_daily_sync
wp cron event run --due-now --exclude=acme_send_digest
```

## Test

Run the single hook and read its output, the log and any change in the data. Run the list again and confirm that a recurring event has a new next run. For a mail or payment hook, use a site with a test transport and test data, never live customers.

## Applies to

Plugin and theme developers debugging scheduled work, and operators running a system cron. Events started this way run in the CLI context, where constants, the user and the request data differ from a web run.
