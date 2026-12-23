---
slug: secrets-and-personal-data-in-logs
title: "Passwords, tokens and personal data written to logs and debug output"
type: security
status: released
topic: secrets
wordpress: {}
source: "https://developer.wordpress.org/advanced-administration/debug/debug-wordpress/"
summary: "Code that writes whole requests, API responses or user objects with error_log(), print_r() or var_dump() puts passwords, tokens and email addresses into a file or a page that others can read. Log what you need to find the error, not the values."
fix: "Log an event name, an ID and an error code. Strip keys, passwords and addresses before logging, keep WP_DEBUG_DISPLAY false on live sites, and keep the log out of the web root."
aliases: ["error_log password", "print_r request log", "var_dump in plugin", "WP_DEBUG_LOG", "WP_DEBUG_DISPLAY", "debug.log public", "log api response", "sensitive data in log", "personal data logging", "log file in uploads"]
updated: 2026-12-20
---

## Why

A debug line is easy to add and hard to remember. `error_log( print_r( $_POST, true ) )` writes the password and the nonce of a login form. A logged API response can hold the access token that you sent with it. With `WP_DEBUG_LOG` on, the file is `wp-content/debug.log`, which many servers deliver to anyone who asks for it by name, and a plugin that writes its own log into `uploads` has the same problem. With `WP_DEBUG_DISPLAY` on, the same text shows up on the page. Log in a way that helps without secrets: the name of the event, the ID of the record, the status code of the answer. If a request has to be logged for a short time, remove the keys that carry secrets first, and delete the log file when the work is done. Set the log path to a folder outside the web root with `WP_DEBUG_LOG` given a file path.

## Wrong

```php
<?php
$args     = array( 'headers' => array( 'Authorization' => 'Bearer ' . $key ), 'body' => $body );
$response = wp_remote_post( $url, $args );
error_log( 'API call: ' . print_r( array( $url, $args, $response ), true ) );
```

## Right

```php
<?php
$response = wp_remote_post( $url, array( 'headers' => array( 'Authorization' => 'Bearer ' . $key ), 'body' => $body ) );
if ( is_wp_error( $response ) ) {
	error_log( 'acme: api call failed: ' . $response->get_error_code() );
} elseif ( 200 !== wp_remote_retrieve_response_code( $response ) ) {
	error_log( 'acme: api status ' . wp_remote_retrieve_response_code( $response ) . ' for order ' . (int) $order_id );
}
```

## Test

Run the call, then open the log and search for the key, the password and an email address. The wrong version finds all three. The right version finds an event name, a code and an ID.

## Applies to

`error_log()`, `print_r()`, `var_dump()`, `wc_get_logger()` and any custom log file. Keep `WP_DEBUG_DISPLAY` set to false on live sites. OWASP Top 10: security logging and alerting failures.
