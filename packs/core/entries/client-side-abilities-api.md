---
slug: client-side-abilities-api
title: "Client-side Abilities API: @wordpress/abilities and @wordpress/core-abilities"
type: change
status: released
topic: abilities-api
wordpress:
  min: "7.0"
source: "https://make.wordpress.org/core/2026/03/24/client-side-abilities-api-in-wordpress-7-0/"
summary: "WordPress 7.0 adds two script modules: @wordpress/abilities (store, registerAbility, executeAbility) and @wordpress/core-abilities (loads the abilities registered in PHP over REST); enqueue them with wp_enqueue_script_module()."
fix: "Enqueue @wordpress/core-abilities for server abilities or only @wordpress/abilities for your own; register the category first and handle the error codes of executeAbility()."
aliases: ["registerAbility", "executeAbility", "registerAbilityCategory", "getAbilities", "core/abilities store", "client side abilities", "ability_permission_denied", "ability_invalid_input", "webmcp abilities", "wp_enqueue_script_module abilities"]
updated: 2026-12-20
---

## Why

The PHP Abilities API has a JavaScript counterpart in 7.0. `@wordpress/abilities` is a plain state package: store, registration, queries and execution, with no server calls. `@wordpress/core-abilities` is the WordPress layer. When it loads, it fetches the abilities and categories from `/wp-abilities/v1/` and registers them in the same store, so only abilities exposed to REST show up. Core loads it on all admin screens; a plugin on another screen enqueues it with `wp_enqueue_script_module( '@wordpress/core-abilities' )`. A plugin that only has its own client abilities enqueues just `@wordpress/abilities`.

These are script modules, so import them with `import` or `await import()`, not from a `wp.*` global. A category must exist before an ability that uses it; its slug is lowercase letters, digits and dashes. `registerAbility()` takes `name`, `label`, `description`, `category`, `callback`, and optional `input_schema`, `output_schema`, `permissionCallback` and `meta.annotations`. `executeAbility()` checks input and output against the schemas and throws an error with the code `ability_invalid_input`, `ability_invalid_output` or `ability_permission_denied`.

For a server ability, execution goes over REST. The method follows the annotations: `readonly` uses GET, `destructive` together with `idempotent` uses DELETE, everything else POST. Client abilities and categories can be removed with `unregisterAbility()` and `unregisterAbilityCategory()`. For reactive reads use `useSelect` with the `core/abilities` store.

## Right

```js
const { registerAbilityCategory, registerAbility, executeAbility } = await import( '@wordpress/abilities' );

registerAbilityCategory( 'acme-actions', {
	label: 'Acme actions',
	description: 'Actions provided by Acme',
} );

registerAbility( {
	name: 'acme/open-settings',
	label: 'Open settings',
	description: 'Opens the Acme settings page',
	category: 'acme-actions',
	callback: async () => {
		window.location.href = 'options-general.php?page=acme';
		return { success: true };
	},
} );

try {
	await executeAbility( 'acme/open-settings' );
} catch ( error ) {
	// error.code is one of the ability_* codes.
}
```

## Test

Enqueue `@wordpress/abilities` on a plugin screen and run the code: the ability is listed by `getAbilities()` and the page changes. Pass input that breaks the schema and check for `ability_invalid_input`. Register the ability with an unknown category and check that it fails.

## Applies to

Admin pages, the editor and browser agents that talk to abilities on WordPress 7.0 and later. The PHP side is in the entry on registering an ability.
