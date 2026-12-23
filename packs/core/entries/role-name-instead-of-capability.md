---
slug: role-name-instead-of-capability
title: "Access decided by role name instead of capability"
type: ai-mistake
status: released
wordpress:
  min: "2.0"
source: "https://developer.wordpress.org/reference/functions/current_user_can/"
summary: "Checking $user->roles or current_user_can( 'administrator' ) ties access to a role name. Custom roles, extra capabilities and plugins that change roles are not seen."
fix: "Check the capability the action needs, such as manage_options, or a meta capability like edit_post with the object ID."
aliases: ["in_array roles", "current_user_can administrator", "check role", "role check", "user roles", "capability instead of role", "administrators", "admins only", "menu item", "who may see", "permissions"]
signals:
  - match: 'current_user_can\s*\(\s*[''"](?:administrator|editor|author|contributor|subscriber)[''"]'
    class: context
    language: php
    condition: "Is the argument a role name used to grant access instead of a capability?"
updated: 2026-12-20
---

## Why

A role is only a named set of capabilities, and sites change that set. A site can add a `shop_manager` role with `manage_options`, give a single user an extra capability, or remove one from the administrator role. A check against the string `administrator`, whether through `current_user_can()` or by reading `$user->roles`, locks out the first two and still lets in a user who was stripped of the capability. The `current_user_can()` documentation says that checking against roles is only supported in part and discouraged because it can give unreliable results.

## Wrong

```php
<?php
function acme_can_reset() {
	return current_user_can( 'administrator' );
}
```

## Right

```php
<?php
function acme_can_reset() {
	return current_user_can( 'manage_options' );
}
```

## Test

Create a role with the needed capability and no relation to the administrator role: `wp role create site_manager "Site manager"`, then `wp cap add site_manager manage_options`. Give it to a test user and run the check as that user. The wrong version answers `false`, the right one `true`.

## Applies to

Authorization checks. Reading the role to show it, or listing users with a role through `get_users()`, is not an access check. For something tied to one object use the meta capability, for example `current_user_can( 'edit_post', $post_id )`.
