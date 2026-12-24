---
slug: sanitize-text-field-changes-plain-text
title: "sanitize_text_field() changes plain text: 50%ab becomes 50 and < 50 becomes &lt; 50"
type: ai-mistake
status: released
wordpress: {}
topic: untrusted-input
source: "https://developer.wordpress.org/reference/functions/sanitize_text_field/"
summary: "sanitize_text_field() turns 50%ab into 50 and < 50 into &lt; 50, which silently breaks codes, stored choices and comparisons."
fix: "Compare a choice with the list of allowed values, and check an exact code against its own format, instead of cleaning it. For a format, test is_string() first."
aliases: ["percent sign removed", "sanitize_text_field percent", "text changed after saving", "less than sign entity saved", "coupon code altered"]
updated: 2026-12-24
---

## Why

The function is meant for a simple line of text. It removes tags, line breaks, tabs and repeated spaces, it removes every `%` together with the two hexadecimal characters after it, and it turns a `<` with no `>` after it into `&lt;`. A stored value that has to stay exactly as it was, such as the key of an option or a code, can come out different, and a later comparison fails. For such a value the question is not how to clean it, but whether it is valid.

## Wrong

```php
<?php
check_admin_referer( 'my_plugin_save_size' );
if ( ! current_user_can( 'manage_options' ) ) {
	wp_die( esc_html__( 'You are not allowed to do this.', 'my-plugin' ) );
}
$allowed = array( '< 50', '50%ab', 'other' );
$value   = sanitize_text_field( wp_unslash( $_POST['size'] ?? '' ) );
if ( in_array( $value, $allowed, true ) ) { // Never true for the first two.
	update_option( 'my_plugin_size', $value );
}
```

## Right

```php
<?php
check_admin_referer( 'my_plugin_save_size' );
if ( ! current_user_can( 'manage_options' ) ) {
	wp_die( esc_html__( 'You are not allowed to do this.', 'my-plugin' ) );
}
$allowed = array( '< 50', '50%ab', 'other' );
$value   = wp_unslash( $_POST['size'] ?? '' ); // phpcs:ignore WordPress.Security.ValidatedSanitizedInput.InputNotSanitized -- compared with a fixed list.
if ( in_array( $value, $allowed, true ) ) {
	update_option( 'my_plugin_size', $value );
}
```

## Test

Send `50%ab` as `size`. The wrong code stores nothing, because the value became `50`. The right code stores `50%ab`. A value that is not in the list is refused by both.

## Applies to

Values that must stay exact and can be checked against a list or a format. `sanitize_text_field()` remains right for an ordinary line of text, and every value is escaped when it is printed, for example with `esc_html()`.
