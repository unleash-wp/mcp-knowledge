---
slug: application-password-created-email
title: "Application password created: notification email and unslashed hook data"
type: change
status: released
topic: users-and-roles
wordpress:
  min: "7.2"
source: "https://make.wordpress.org/core/2026/11/19/miscellaneous-developer-changes-in-wordpress-7-2/"
summary: "WordPress 7.2 emails the user when an application password is created, controlled by wp_send_application_password_created_email and wp_application_password_created_email, and the create and update hooks now pass unslashed data."
fix: "Filter or unhook the notification if your plugin sends its own, stop calling wp_unslash() in wp_create_application_password callbacks, and wrap raw input in wp_slash() when you call the methods."
aliases: ["wp_application_password_created_notification", "wp_send_application_password_created_email", "wp_application_password_created_email", "wp_create_application_password", "wp_update_application_password", "create_new_application_password slashed", "application password email"]
updated: 2026-12-20
---

## Why

`wp_application_password_created_notification()` is hooked to `wp_create_application_password` and sends an email whenever `create_new_application_password()` succeeds, from the profile, the Authorize Application screen, REST or direct code. No mail goes out when the user is unknown, the address is invalid or the password has no name. The filter `wp_send_application_password_created_email( $send, $user, $new_item )` decides; `wp_application_password_created_email( $email, $user, $new_item )` changes `to`, `subject`, `message` and `headers`. Placeholders such as `###USERNAME###` and `###SITENAME###` are replaced after the filter, and the subject goes through `sprintf()` with the site title, so keep its `%s` and write a literal percent as `%%`. `$new_item['password']` is a hash. Both methods expect slashed input and now call `wp_unslash()` themselves, so the hooks `wp_create_application_password` and `wp_update_application_password` and the returned `$new_item` hold clean values: `Bob's App` no longer arrives as `Bob\'s App`. A callback that unslashes again strips real backslashes. Stored names now keep backslashes across later saves. A site that sends its own notice should return false from the filter.

## Right

```php
<?php
add_filter(
	'wp_send_application_password_created_email',
	static function ( $send, $user, $new_item ) {
		return 'my-own-notifier' === $new_item['name'] ? false : $send;
	},
	10,
	3
);

$created = WP_Application_Passwords::create_new_application_password(
	$user_id,
	wp_slash( array( 'name' => $name ) )
);
```

## Test

On 7.2 create an application password for a user with a valid address: one email is sent. Name it `Bob's App` and check that the action receives it without a backslash.

## Applies to

Plugins that create application passwords or hook their actions, on WordPress 7.2 and later.
