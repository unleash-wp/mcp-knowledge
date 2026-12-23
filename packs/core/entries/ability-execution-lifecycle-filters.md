---
slug: ability-execution-lifecycle-filters
title: "Hooks around ability execution: wp_pre_execute_ability, wp_ability_invoked, permission and result filters"
type: change
status: released
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/07/29/new-execution-lifecycle-filters-for-the-abilities-api-in-wordpress-7-1/"
summary: "Since WordPress 7.1 an ability run can be observed with wp_ability_invoked, skipped with wp_pre_execute_ability, and changed with wp_ability_normalize_input, wp_ability_permission_result and wp_ability_execute_result."
fix: "Use the filter for the step you need, return the received value when the ability is not yours, and never let a short-circuit or a permission filter widen access."
aliases: ["wp_pre_execute_ability", "wp_ability_invoked", "wp_ability_normalize_input", "wp_ability_permission_result", "wp_ability_execute_result", "wp_ability_validate_output", "WP_Filter_Sentinel", "ability audit log", "ability rate limit", "cache ability result", "wp_before_execute_ability"]
updated: 2026-12-20
---

## Why

Before 7.1 the only hooks around `WP_Ability::execute()` were `wp_before_execute_ability` and `wp_after_execute_ability`, which cannot change anything. WordPress 7.1 adds these steps, in this order:

1. `wp_ability_invoked` (action) fires first, with the raw input, for every call, even those that fail later.
2. `wp_pre_execute_ability` (filter) gets a sentinel object as `$pre`. Return `$pre` unchanged to continue. Any other value, including `null` or `false`, is returned to the caller as the result, and the rest of the run is skipped: no validation and no permission check.
3. `wp_ability_normalize_input` runs after the schema defaults. A `WP_Error` stops the run.
4. `wp_ability_permission_result` gets the result of `permission_callback`. Anything but `true` or a `WP_Error` counts as `false`.
5. `wp_ability_execute_result` gets the callback result, or its `WP_Error`, before the output is validated.

`wp_ability_validate_input` and `wp_ability_validate_output` add custom checks next to the schema. The before and after actions also receive the `WP_Ability` object as last argument, so register them with the matching accepted-args count.

Two rules follow. A cache or mock in `wp_pre_execute_ability` runs before the permission check, so it must not hand a stored result to someone who may not run the ability. A filter on `wp_ability_permission_result` that returns `true` can override a denial, so only add restrictions there. Log only what is safe from `wp_ability_invoked`: the input is raw and may hold secrets. Every filter fires for all abilities, so compare the name first.

## Right

```php
<?php
add_filter(
	'wp_pre_execute_ability',
	static function ( $pre, $ability_name, $input, $ability ) {
		if ( 'acme/sync' !== $ability_name || ! get_option( 'acme_maintenance' ) ) {
			return $pre; // Continue normally.
		}
		return new WP_Error( 'acme_maintenance', __( 'Sync is paused.', 'acme' ), array( 'status' => 503 ) );
	},
	10,
	4
);

add_filter(
	'wp_ability_permission_result',
	static function ( $permission, $ability_name ) {
		if ( 'acme/delete-all' === $ability_name && true === $permission && ! current_user_can( 'manage_options' ) ) {
			return false; // Only narrow, never widen.
		}
		return $permission;
	},
	10,
	2
);
```

## Test

Run the ability while `acme_maintenance` is set: `execute()` returns the `WP_Error` and the callback never runs. Run `acme/delete-all` as an editor: the result is `ability_invalid_permissions`. Call an unrelated ability: nothing changes.

## Applies to

Plugins that audit, cache, rate limit, mock or restrict abilities on WordPress 7.1 and later. On 7.2 the input is also sanitized before the permission step. On 6.9 and 7.0 these hooks do not exist.
