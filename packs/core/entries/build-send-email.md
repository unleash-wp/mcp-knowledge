---
slug: build-send-email
title: "How to send an email with wp_mail"
type: guide
status: released
wordpress:
  min: "5.7"
source: "https://developer.wordpress.org/reference/functions/wp_mail/"
summary: "wp_mail() returns false when sending fails: check the result, build headers only from validated values, keep names and subjects on one line, and send plain text unless you need HTML."
fix: "Take the recipient from admin_email, reject an address that sanitize_email() changed, clean the subject with sanitize_text_field(), pass a header array, handle a false return."
aliases: ["send email", "send mail", "wp_mail", "email notification", "contact form mail", "mail from plugin", "reply-to", "email with wp_mail", "send a message to admin", "notify admin by email", "mail header injection", "Bcc injection", "Cc from form", "recipient from request", "spam relay", "email to address from form"]
updated: 2026-12-20
---

## Why

Treat every value from a form as hostile when it ends up in a mail. `wp_mail()` splits a string `$to` and the values of `Cc`, `Bcc` and `Reply-To` at commas, and a string `$headers` at every line break, so a recipient or header from the request lets a visitor mail anyone through your site. `sanitize_email()` removes line breaks and colons without a warning, so reject an address that it changed, and clean the subject with `sanitize_text_field()`. Use `admin_email` or a fixed list for the recipient and never copy the sender into `From`. Tell the person when `wp_mail()` returns `false`. Plain text needs no escaping; for HTML mail add `Content-Type: text/html; charset=UTF-8` and escape each value with `esc_html()`.

## Right

```php
<?php
function acme_send_contact( $name, $email, $message ) {
	$raw   = is_string( $email ) ? trim( $email ) : '';
	$email = sanitize_email( $raw );
	if ( $email !== $raw || ! is_email( $email ) ) {
		return new WP_Error( 'acme_bad_email', __( 'Please enter a valid email address.', 'acme' ) );
	}
	$subject = sprintf( '[%s] %s', wp_specialchars_decode( get_bloginfo( 'name' ), ENT_QUOTES ), sanitize_text_field( $name ) );
	$headers = array( 'Reply-To: ' . $email );
	if ( ! wp_mail( get_option( 'admin_email' ), $subject, sanitize_textarea_field( $message ), $headers ) ) {
		return new WP_Error( 'acme_mail_failed', __( 'The message could not be sent. Please try again later.', 'acme' ) );
	}
	return true;
}
```

## Test

Call the function with an email of `a@b.test`, a line break and `Bcc: x@y.test`, and a name with a line break: it must return the error and send nothing. Try a name with a comma. Make sending fail on purpose, for example by returning `false` from the `pre_wp_mail` filter, and check the error message.

## Applies to

Mail that a plugin sends from a request. Deliverability, SPF and a mail service are a site setting and are not solved in code. Never send mail from the front end to an address the visitor chose: it makes the site a spam relay. A form that anyone can submit needs a limit on tries (see `login-or-code-check-without-attempt-limit`), or it fills the admin inbox; a nonce only proves the form was loaded and does not stop a flood.
