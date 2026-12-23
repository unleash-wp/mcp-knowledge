---
slug: directory-admin-notices-scoped-and-dismissible
title: "Upgrade notice shown on every admin screen"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/"
summary: "Notices and upgrade prompts of a directory plugin belong on its own screens or must be dismissible, and an iframe is not allowed for its admin pages."
fix: "Show the notice only on the plugin screen, make it dismissible, and remove it when the problem is solved."
aliases: ["Guideline 11", "admin_notices", "dashboard advertising", "dismissible notice", "get_current_screen", "upgrade notice", "Admin Nag", "is_plugin_page"]
updated: 2026-12-20
---

## Why

Guideline 11 asks plugins to feel like part of WordPress. Upgrade prompts, notices and alerts must be limited in scope and used sparingly, either in context or only on the plugin's own settings page. Site wide notices and embedded dashboard widgets must be dismissible or dismiss themselves when the problem is resolved. Error messages must say how to resolve the situation and disappear afterwards. Guideline 8 separately forbids using iframes to connect admin pages.

A notice that appears on every screen, cannot be closed and keeps coming back is the case reviewers flag most. Do not reach for `is_plugin_page()` to scope a notice: it is a deprecated core function and triggers a deprecation notice. Check the current screen instead. The `is-dismissible` class only hides a notice in the browser and stores nothing, so the plugin has to save the dismissal itself.

## Wrong

```php
<?php
add_action( 'admin_notices', function () {
	echo '<div class="notice notice-warning"><p>Upgrade to Acme Pro today.</p></div>';
} );
```

## Right

```php
<?php
add_action( 'admin_init', function () {
	if ( isset( $_GET['acme_dismiss'] ) && current_user_can( 'manage_options' ) ) {
		check_admin_referer( 'acme_dismiss' );
		update_user_meta( get_current_user_id(), 'acme_upsell_dismissed', 1 );
		wp_safe_redirect( remove_query_arg( array( 'acme_dismiss', '_wpnonce' ) ) );
		exit;
	}
} );

add_action( 'admin_notices', function () {
	$screen = get_current_screen();
	if ( ! $screen || 'toplevel_page_acme' !== $screen->id || ! current_user_can( 'manage_options' ) || get_user_meta( get_current_user_id(), 'acme_upsell_dismissed', true ) ) {
		return;
	}
	$url = wp_nonce_url( add_query_arg( 'acme_dismiss', 1 ), 'acme_dismiss' );
	echo '<div class="notice notice-info"><p>' . esc_html__( 'Acme Pro adds more export formats.', 'acme' ) . ' <a href="' . esc_url( $url ) . '">' . esc_html__( 'Dismiss', 'acme' ) . '</a></p></div>';
} );
```

## Test

Open the dashboard, the plugin list and an unrelated settings screen: the notice must not show. On the plugin screen it must offer a dismiss control, and the dismissal must persist after a reload.

## Applies to

Admin notices, dashboard widgets and upsell banners of plugins on WordPress.org. Persist the dismissal per user, show the notice only to users who can act on it, and keep error notices until the cause is fixed.
