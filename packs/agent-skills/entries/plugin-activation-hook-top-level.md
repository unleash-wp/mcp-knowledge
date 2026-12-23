---
slug: plugin-activation-hook-top-level
title: "Activation hook registered inside another hook"
type: guide
status: released
wordpress:
  min: "2.0"
source: "https://developer.wordpress.org/plugins/plugin-basics/activation-deactivation-hooks/"
summary: "register_activation_hook() and register_deactivation_hook() must be called at the top level of the main plugin file, because plugins_loaded and init have already fired when the plugin file is included during activation, so a hook added from them never runs."
fix: "Move the call out of the callback to the top level of the main plugin file and pass __FILE__ of that file."
aliases: ["register_activation_hook", "register_deactivation_hook", "activation does not run", "activation hook not firing", "plugins_loaded", "activate plugin"]
updated: 2026-12-20
---

## Why

WordPress includes the plugin file during the activation request and then fires `activate_{plugin}`. `plugins_loaded` and `init` have already fired by then, so a hook added from their callbacks is never registered and the setup code silently does not run. The hook is also tied to the path it receives: it must be the main plugin file that carries the header, and a path from an included file registers a hook that nothing fires. Activation runs in a special context, so the callback should not assume that the plugin's own hooks are registered.

## Wrong

```php
<?php
add_action( 'plugins_loaded', function () {
	register_activation_hook( __FILE__, 'acme_activate' );
} );
```

## Right

```php
<?php
register_activation_hook( __FILE__, 'acme_activate' );
register_deactivation_hook( __FILE__, 'acme_deactivate' );
```

## Test

Deactivate and activate the plugin, then check for the effect of `acme_activate()`, such as a stored option or a created table. With a class-based plugin, confirm the call sits in the main file and not in the class file.

## Applies to

Main plugin files. Network activation fires the same hook once per request for the network, not once per site, so per-site setup needs its own loop.
