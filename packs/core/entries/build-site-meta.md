---
slug: build-site-meta
title: "How to store data per site on a network with site meta"
type: guide
status: released
wordpress:
  min: "7.2"
source: "https://developer.wordpress.org/reference/functions/register_site_meta/"
summary: "On a network, site meta keeps values per site in its own table; register the key with register_site_meta(), guard every call with is_multisite() and read with get_site_meta()."
fix: "Guard with is_multisite() and function_exists(), call register_site_meta() on init, and use add, update and get_site_meta() with a site ID."
aliases: ["site meta", "blog meta", "network site data", "multisite per site", "register_site_meta", "get_site_meta", "update_site_meta", "store data per site", "multisite settings per site", "network wide"]
updated: 2026-12-20
---

## Why

Site meta belongs to the sites of a network: its table (`blogmeta`) is one of the multisite tables, so a single site has none, and registered keys apply only there. Guard the code with `is_multisite()`. `register_site_meta()` is new in 7.2 and wraps `register_meta( 'blog', ... )`; the meta functions `add_site_meta()`, `update_site_meta()` and `get_site_meta()` are older (5.1), so on 7.1 and earlier call `register_meta( 'blog', ... )` yourself or skip the registration. Pass a `type`, `single` and a `sanitize_callback`, and check a capability such as `manage_sites` before you write: meta is not protected by registration alone. `update_site_meta()` returns `false` both for a failure and for an unchanged value, so do not read `false` as an error.

## Right

```php
<?php
add_action(
	'init',
	function () {
		if ( ! is_multisite() ) {
			return;
		}
		$args = array(
			'type'              => 'string',
			'single'            => true,
			'sanitize_callback' => 'sanitize_text_field',
		);
		if ( function_exists( 'register_site_meta' ) ) {
			register_site_meta( 'acme_region', $args );
		} else {
			register_meta( 'blog', 'acme_region', $args );
		}
	}
);

function acme_set_region( $site_id, $region ) {
	if ( ! is_multisite() || ! current_user_can( 'manage_sites' ) ) {
		return false;
	}
	update_site_meta( absint( $site_id ), 'acme_region', $region );
	return get_site_meta( absint( $site_id ), 'acme_region', true ) === sanitize_text_field( $region );
}
```

## Test

On a network call `acme_set_region()` as a super admin and as a site administrator (`false`). Store `<b>x</b>` and check that tags are removed. On a single site call it: `false`, no error and no table query.

## Applies to

Network plugins that keep a value per site. For one value that all sites share use network options (`get_site_option()`); for values of a single site on a single install use normal options. Reading the key for the REST API or an editor is not covered here.
