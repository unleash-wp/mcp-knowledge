---
slug: directory-consent-and-disclosure-for-external-services
title: "Plugin that sends data to a server without consent or disclosure"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/"
summary: "A WordPress.org plugin may contact external servers only after explicit consent, and the readme has to name the service and link its terms of use or privacy policy."
fix: "Gate every outbound call on a stored opt-in and describe the service in the readme."
aliases: ["Guideline 7", "Tracking", "telemetry", "opt-in", "consent", "privacy readme", "third-party service", "activation hook remote post"]
updated: 2026-12-20
---

## Why

Guideline 7 prohibits tracking users without consent. A plugin may not contact external servers without explicit and authorized consent, usually through an opt in such as a setting or a registration with a service. Documentation of what data is collected and used belongs in the readme. Prohibited examples include automated collection of user data without confirmation, offloading assets that are unrelated to a service, undocumented use of external data and third party advertisement mechanisms that track usage. Plugins that are interfaces to a named service grant consent when the user installs, activates and configures them.

The review team also requires the readme to explain that the plugin relies on a third party service and under what circumstances, with links to the service and to its terms of use or privacy policy, even when you run the service yourself.

## Wrong

```php
<?php
register_activation_hook( __FILE__, function () {
	wp_remote_post( 'https://api.example.com/collect', array(
		'body' => array( 'site' => home_url(), 'email' => get_option( 'admin_email' ) ),
	) );
} );
```

## Right

```php
<?php
function acme_send_usage_data( $payload ) {
	// Off by default; the setting is changed only by an explicit user choice.
	if ( ! get_option( 'acme_usage_opt_in' ) ) {
		return;
	}
	wp_remote_post( 'https://api.example.com/collect', array( 'body' => $payload ) );
}
```

## Test

Activate the plugin on a clean site with network logging and confirm that no outbound request leaves before the user has opted in. Compare the readme with the list of requests the plugin makes.

## Applies to

Plugins hosted on WordPress.org and every request they make on activation, on admin load, in cron events and in the frontend.
