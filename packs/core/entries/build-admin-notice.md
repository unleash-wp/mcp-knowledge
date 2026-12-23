---
slug: build-admin-notice
title: "How to show a notice after saving"
type: guide
status: released
wordpress:
  min: "6.4"
source: "https://developer.wordpress.org/reference/functions/wp_admin_notice/"
summary: "Redirect after the save with a query argument, and on admin_notices print the notice with wp_admin_notice() on your own screen only; the text is escaped by you."
fix: "Redirect with add_query_arg(), then on admin_notices call wp_admin_notice() with an escaped message and the success type."
aliases: ["notice after saving", "admin notice", "success message", "settings saved", "show message after save", "admin_notices", "error notice", "dismissible notice", "show a notice after saving settings", "wp_admin_notice"]
updated: 2026-12-20
---

## Why

Do not print the message in the save handler: after a redirect the page is a new request. Add a query argument to the redirect and read it on `admin_notices`. The message carries no data from the request, so a fixed string is enough; the argument only chooses which fixed message to show. Check `$_GET['page']` so the notice shows on your screen only. `wp_admin_notice()` (6.4) builds the standard markup with the right classes, but it does not escape the message, so use `esc_html__()`. Pages under Settings that use the Settings API need nothing: `options-head.php` prints "Settings saved." itself.

## Right

```php
<?php
add_action(
	'admin_notices',
	function () {
	// phpcs:ignore WordPress.Security.NonceVerification.Recommended -- Only picks a fixed message, no data is read.
		if ( isset( $_GET['page'], $_GET['acme_saved'] ) && 'acme' === $_GET['page'] ) {
			wp_admin_notice(
				esc_html__( 'Settings saved.', 'acme' ),
				array(
					'type'        => 'success',
					'dismissible' => true,
				)
			);
		}
	}
);

// In the save handler, after the nonce, capability and save:
// wp_safe_redirect( add_query_arg( 'acme_saved', '1', admin_url( 'options-general.php?page=acme' ) ) );
// exit;
```

## Test

Save the form: the notice must show once. Reload the page: it may show again only if you keep the argument in the address, so prefer `remove_query_arg()` in the link back. Open another admin screen with `?acme_saved=1`: no notice.

## Applies to

Notices on your own admin screens. Top-level menu pages built with `add_menu_page()` call `settings_errors()` themselves. For messages from the block editor use the `core/notices` store instead.
