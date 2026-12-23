---
slug: ajax-nopriv-write
title: "Logged-out AJAX action that writes or deletes data"
type: ai-mistake
status: released
wordpress:
  min: "4.7"
source: "https://developer.wordpress.org/reference/hooks/wp_ajax_nopriv_action/"
summary: "A wp_ajax_nopriv_ action runs for anyone on the internet, so it must not change or delete existing data. A public form may add an entry of a fixed kind, with every field validated and protection against floods."
fix: "For anything but a public form that adds one entry of a fixed kind: register the action only with wp_ajax_ or admin_post_ and check a capability before writing."
aliases: ["nopriv", "AJAX without login", "AJAX logged out", "admin-ajax unauthenticated", "wp_ajax_nopriv", "ajax", "without page reload", "ajax request", "submit a form"]
signals:
  - match: '(?:^|[;{}>)])[ \t]*add_action\s*\(\s*[''"](?:wp_ajax|admin_post)_nopriv_'
    flags: 'm'
    class: context
    language: php
    condition: "Can a visitor do more than add one entry of a fixed kind, such as change or delete data, or choose a post type, status, role or mail recipient? If not, a public form needs this hook."
updated: 2026-12-20
---

## Why

`wp_ajax_nopriv_{action}` fires for visitors who are not logged in, and `admin-ajax.php` needs no login to reach it. A nonce does not help here: WordPress creates the same nonce for every guest because their user ID is 0. A common mistake is registering the same callback on both `wp_ajax_` and `wp_ajax_nopriv_` so that the button also works when logged out. The callback then updates options, deletes posts or sends mail for anyone who knows the action name.

## Wrong

```php
<?php
add_action( 'wp_ajax_nopriv_acme_delete_entry', 'acme_delete_entry' );
add_action( 'wp_ajax_acme_delete_entry', 'acme_delete_entry' );

function acme_delete_entry() {
	wp_delete_post( absint( $_POST['entry_id'] ), true );
	wp_send_json_success();
}
```

## Right

```php
<?php
add_action( 'wp_ajax_acme_delete_entry', 'acme_delete_entry' );

function acme_delete_entry() {
	check_ajax_referer( 'acme_delete_entry' );
	$entry_id = absint( $_POST['entry_id'] ?? 0 );
	if ( ! current_user_can( 'delete_post', $entry_id ) ) {
		wp_send_json_error( null, 403 );
	}
	if ( ! wp_delete_post( $entry_id, true ) ) {
		wp_send_json_error( null, 500 );
	}
	wp_send_json_success();
}
```

## Test

Send the request to `admin-ajax.php` without a login cookie and confirm that nothing changes and no success answer comes back. Repeat as a subscriber with a valid nonce and expect a 403 answer.

## Applies to

`wp_ajax_nopriv_{action}` and `admin_post_nopriv_{action}` handlers. A guest action that only reads public data is fine. If guests must submit something, such as a contact form, the handler writes only to its own storage, validates every field and limits the rate. A nonce adds little for guests: it is the same for all of them and goes stale in a page cache. If you use one, a failed nonce must lead back to the form with a message. Logged-in users, actions that need a capability and changes to an account or a record keep their nonce.
