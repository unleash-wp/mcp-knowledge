---
slug: build-public-form
title: "How to handle a form for visitors on the front end"
type: guide
status: released
topic: plugin-basics
wordpress:
  min: "4.9"
source: "https://developer.wordpress.org/reference/hooks/template_redirect/"
summary: "A form in a shortcode or block posts to its own page. Handle it on template_redirect, before any output: on an error show the form again with the values and a message, on success redirect to get_permalink() and show the thank you message."
fix: "Handle the form on template_redirect, keep errors and values for the form, and redirect to get_permalink() with a result argument only on success."
aliases: ["public form", "contact form", "front end form", "frontend form", "shortcode form", "form for guests", "visitors submit", "logged-out form", "form validation message", "keep form values after error", "thank you message", "application form", "signup form", "post redirect get"]
signals:
  - match: '\bwp_get_referer\s*\('
    class: context
    language: php
    stripStrings: true
    condition: "Does the form post to the page it stands on? Then wp_get_referer() returns false, and a fallback to the home page hides the message."
    unless: '\b(?:check_admin_referer|check_ajax_referer|admin_url)\s*\('
    unlessIn: function
updated: 2026-12-20
---

## Why

A shortcode runs while the page is being printed. In a classic theme the headers are already sent by then, so a redirect from inside the shortcode fails. `template_redirect` runs before any output and the current page is known.

On an error do not call `wp_die()`: the visitor lands on an empty page and has to go back. Show the form again with a message and the typed values. A file has to be chosen again, browsers do not allow a preset.

On success redirect and `exit`, so a reload does not send the form twice. Redirect to `get_permalink()`. `wp_get_referer()` returns `false` when the form posts to its own page, and a fallback to the home page hides the thank you message.

No capability check is needed when the form only adds a new entry. A nonce adds little for guests: it is the same for all of them and goes stale in a page cache. If you use one, a failed nonce must lead back to the form with a message. Limit the rate against spam; `missing-nonce` says when a guest form can do without the nonce. For uploads see `upload-without-file-type-check`, and `private-upload-readable-by-anyone` when the file is personal.

## Wrong

```php
<?php
function acme_render_form() {
	if ( isset( $_POST['acme_name'] ) ) {
		acme_save_entry( sanitize_text_field( wp_unslash( $_POST['acme_name'] ) ) );
		$back = wp_get_referer() ? wp_get_referer() : home_url( '/' );
		wp_safe_redirect( add_query_arg( 'acme_sent', '1', $back ) );
		exit;
	}
}
add_shortcode( 'acme_form', 'acme_render_form' );
```

## Right

```php
<?php
add_action( 'template_redirect', 'acme_handle_form' );
function acme_handle_form() {
	global $acme_form;
	$acme_form = array(
		'errors' => array(),
		'name'   => '',
	);
	if ( ! isset( $_POST['acme_form_nonce'] ) || ! is_singular() ) {
		return;
	}
	$acme_form['name'] = isset( $_POST['acme_name'] ) ? mb_substr( sanitize_text_field( wp_unslash( $_POST['acme_name'] ) ), 0, 100 ) : '';
	// Limit tries per visitor here, see login-or-code-check-without-attempt-limit.
	if ( ! wp_verify_nonce( sanitize_key( $_POST['acme_form_nonce'] ), 'acme_form' ) ) {
		$acme_form['errors'][] = __( 'The form has expired. Please send it again.', 'acme' );
	} elseif ( '' === $acme_form['name'] ) {
		$acme_form['errors'][] = __( 'Please enter your name.', 'acme' );
	} elseif ( ! acme_save_entry( $acme_form['name'] ) ) {
		$acme_form['errors'][] = __( 'Your entry could not be saved. Please try again.', 'acme' );
	} else {
		wp_safe_redirect( add_query_arg( 'acme_sent', '1', get_permalink( get_queried_object_id() ) ) );
		exit;
	}
}

add_shortcode( 'acme_form', 'acme_render_form' );
function acme_render_form() {
	global $acme_form;
	// phpcs:ignore WordPress.Security.NonceVerification.Recommended -- Only picks which message to show.
	if ( isset( $_GET['acme_sent'] ) ) {
		return '<p role="status">' . esc_html__( 'Thank you.', 'acme' ) . '</p>';
	}
	ob_start();
	foreach ( $acme_form['errors'] ?? array() as $message ) {
		echo '<p role="alert">' . esc_html( $message ) . '</p>';
	}
	?>
	<form method="post">
		<?php wp_nonce_field( 'acme_form', 'acme_form_nonce' ); ?>
		<label for="acme-name"><?php esc_html_e( 'Name', 'acme' ); ?></label>
		<input id="acme-name" name="acme_name" maxlength="100" value="<?php echo esc_attr( $acme_form['name'] ?? '' ); ?>" required>
		<button><?php esc_html_e( 'Send', 'acme' ); ?></button>
	</form>
	<?php
	return ob_get_clean();
}
```

## Test

Log out. Send the form with an empty name by switching off the browser check: the form comes back with a message. Send it with a name: the address ends in `acme_sent=1` and the thank you message shows. Reload: no second entry is saved. Repeat with a classic theme.

## Applies to

Shortcodes, dynamic blocks and templates with a form for visitors or logged-in users. `acme_save_entry()` stands for your own storage and checks the length of every field itself. The example handles forms on single posts and pages; for a form on an archive replace `is_singular()` and the redirect target. A form that changes or deletes existing data also needs `current_user_can()` or a check that the entry belongs to the user.
