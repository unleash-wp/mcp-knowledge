---
slug: hook-offer-own-hooks-prefix-docs-deprecated
title: "Providing your own hooks: prefix the name, document the arguments, and retire it with apply_filters_deprecated"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/plugins/hooks/custom-hooks/"
summary: "A hook you create is public API: its name needs your prefix, its arguments need a doc block, and when you rename it the old name must keep working through the deprecated functions."
fix: "Name hooks prefix_thing, document parameters with @param, and call apply_filters_deprecated() or do_action_deprecated() for the old name."
aliases: ["custom hook", "create own hook", "do_action custom", "apply_filters_deprecated", "do_action_deprecated", "hook naming prefix", "rename hook backward compatibility", "document hook"]
updated: 2026-12-20
---

## Why

Other code hooks into the names you fire, so a name is a promise. A bare name such as `before_save` can collide with another plugin that fires the same name with different arguments, so use your slug as prefix, in lowercase with underscores. Put a doc block above the call that lists each argument and its type, the hook type and the version it was added; tools read it. When you rename a hook, keep the old one alive: `apply_filters_deprecated( $old, array( $value ), $version, $new )` and `do_action_deprecated()` call old callbacks only if there are any, and then report the use through `_deprecated_hook()`. The version, the replacement and an optional message are the last three arguments. Do not fire both without the deprecated functions, otherwise nothing tells developers to move.

## Wrong

```php
<?php
function acme_render( $html ) {
	return apply_filters( 'render_output', $html );
}
```

## Right

```php
<?php
function acme_render( $html ) {
	/**
	 * Filters the HTML of the Acme box.
	 *
	 * @since 1.2.0
	 *
	 * @param string $html The markup.
	 */
	$html = apply_filters( 'acme_render_output', $html );

	// Old name from 1.1, kept for sites that still use it.
	return apply_filters_deprecated( 'acme_output', array( $html ), '1.2.0', 'acme_render_output' );
}
```

## Test

Add a callback to the old name and load the page. The right code still runs it and logs a deprecation notice with `WP_DEBUG`; with no callback nothing is logged. In the core source `apply_filters_deprecated()` returns its first array item when `has_filter()` is false.

## Applies to

Plugins and themes that fire their own actions and filters.
