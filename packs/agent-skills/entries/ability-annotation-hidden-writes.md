---
slug: ability-annotation-hidden-writes
title: "Ability marked readonly that still writes"
type: guide
status: released
wordpress:
  min: "6.9"
source: "https://github.com/WordPress/wordpress-develop/blob/6a222c3a55efc98072b6acfed96ddabc0eb531d1/src/wp-includes/abilities-api/class-wp-ability.php"
summary: "readonly: true must hold on every path of the callback, including writes hidden in core hooks, option updates, queued jobs and listeners; if it does not, split the ability or change the annotation."
fix: "Remove the write from the readonly ability, or annotate it readonly: false and describe the side effect."
aliases: ["readonly annotation", "hidden side effect", "ability side effect", "update_option readonly", "scheduled action", "wrong idempotent annotation"]
updated: 2026-12-20
---

## Why

Clients call a readonly ability freely, in dry runs and in parallel, because core describes it as leaving the environment unchanged. Unit tests miss a lie here, since the test double looks like the real writer. Writes hide in `update_option()` for a last-run timestamp, in `wp_insert_post()` which fires `save_post` to listeners that write elsewhere, in `wp_schedule_single_event()` and other queued jobs, and in `do_action()` calls with writing listeners. Queued work also breaks `idempotent: true`, because every call adds a job.

## Wrong

```php
<?php
wp_register_ability( 'acme/get-report', array(
	'label'               => __( 'Get report', 'acme' ),
	'description'         => __( 'Returns the latest report.', 'acme' ),
	'category'            => 'acme',
	'execute_callback'    => function () {
		update_option( 'acme_last_report_view', time() );
		return acme_build_report();
	},
	'permission_callback' => 'acme_can_view_report',
	'meta'                => array( 'annotations' => array( 'readonly' => true ) ),
) );
```

## Right

```php
<?php
wp_register_ability( 'acme/get-report', array(
	'label'               => __( 'Get report', 'acme' ),
	'description'         => __( 'Returns the latest report.', 'acme' ),
	'category'            => 'acme',
	'execute_callback'    => 'acme_build_report',
	'permission_callback' => 'acme_can_view_report',
	'meta'                => array( 'annotations' => array( 'readonly' => true ) ),
) );
```

## Test

Snapshot options, posts and scheduled events, run the ability twice, and compare. Any difference contradicts `readonly: true`. Grep the callback and the functions it calls for `update_`, `wp_insert_`, `wp_schedule_` and `do_action`.

## Applies to

Every ability annotated `readonly` or `idempotent`. A cache write such as `set_transient()` may be accepted when it only speeds up the next read. The examples use the category acme, which must be registered first, see ability-register-on-api-hooks.
