---
slug: directory-no-trialware-local-features
title: "Locking a local feature behind a licence check in a directory plugin"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/"
summary: "A plugin hosted on WordPress.org may not lock, cap or expire functionality that runs locally until a payment, so keep paid code in a separate add-on or in a real service."
fix: "Remove the gate on the local feature and move paid code into an add-on hosted outside WordPress.org."
aliases: ["trialware", "Guideline 5", "Freemium", "license check", "Upsell", "plugin rejected", "wordpress.org Review", "lock premium features"]
updated: 2026-12-20
---

## Why

Guideline 5 says plugins may not contain functionality that is restricted or locked until payment or upgrade, and that functionality may not be disabled after a trial period or a quota. Plugins that offer only sandbox access to a service count as trial plugins too. The review team recommends add-on plugins hosted outside WordPress.org for premium code. Paid functionality in a service is allowed under guideline 6 when the code of the plugin is fully available, and a service must offer functionality of substance. A service whose only job is to validate a licence while the feature runs locally is not allowed.

Upsell notices are acceptable inside the limits of guideline 11: scoped, dismissible and not blocking.

## Wrong

```php
<?php
// A local feature that stops working without a licence.
if ( ! acme_has_paid_licence() ) {
	wp_die( 'Upgrade to export more than 100 items.' );
}
$limit = acme_has_paid_licence() ? 10000 : 100;
```

## Right

```php
<?php
// The free path works end to end; an add-on extends it through a hook.
$limit = (int) apply_filters( 'acme_export_limit', 10000 );
acme_render_export( $limit );
do_action( 'acme_after_export_screen' );
```

## Test

Install the directory version on a clean site without any licence and walk through every feature. Each one must complete without a locked screen, an expiry or an artificially low cap. Search the code for licence checks that guard local behaviour.

## Applies to

Plugins submitted to or hosted on WordPress.org. Plugins distributed elsewhere follow their own terms, and paid add-ons outside the directory may contain licence checks.
