---
slug: security-release-7-1-3-hook-name-from-request
title: "A hook name built from request values"
type: ai-mistake
status: released
wordpress: {}
source: "https://wordpress.org/news/2026/10/wordpress-7-1-3-maintenance-and-security-release/"
summary: "Release 7.1.3 fixed forgeable parameters in a {status}_{type} hook that could collide with the name of another action. Code that builds a hook name from request values lets the sender fire any hook whose name it can spell."
fix: "Build dynamic hook names only from values you checked against a list in code, and prefix them with your plugin slug."
aliases: ["dynamic hook name", "do_action variable name", "action name collision", "do_action from request", "apply_filters name from input", "hook name injection", "publish_post hook", "dynamic action"]
updated: 2026-12-20
---

## Why

Core names many hooks from a status and a type, such as `publish_post` or `draft_page`. A handler that builds `"{$status}_{$type}"` from request fields and passes the string to `do_action()` or `apply_filters()` runs every callback that is attached to the resulting name. The sender picks the name, so it can pick the name of a hook that sends mail, changes a role or clears a cache, and the handler runs it with the sender's arguments. 7.1.3 closed such a case in core. In your own code a hook name is part of the program: keep it fixed or choose it from an array of allowed names, and add your slug in front so that it cannot equal a core name.

## Wrong

```php
<?php
add_action( 'wp_ajax_acme_notify', function () {
	do_action( "{$_POST['status']}_{$_POST['type']}", absint( $_POST['id'] ) );
} );
```

## Right

```php
<?php
add_action( 'wp_ajax_acme_notify', function () {
	check_ajax_referer( 'acme_notify' );
	$allowed = array( 'draft' => 'acme_draft_notify', 'ready' => 'acme_ready_notify' );
	$status  = sanitize_key( wp_unslash( $_POST['status'] ?? '' ) );
	if ( ! isset( $allowed[ $status ] ) || ! current_user_can( 'edit_posts' ) ) {
		wp_send_json_error( null, 403 );
	}
	do_action( $allowed[ $status ], absint( $_POST['id'] ?? 0 ) );
	wp_send_json_success();
} );
```

## Test

Send `status=publish` and `type=post`. The wrong version fires `publish_post`. The right version refuses because the status is not in the list.

## Applies to

`do_action()`, `apply_filters()`, `call_user_func()` and `do_action_ref_array()` with a name that contains request or stored text.
