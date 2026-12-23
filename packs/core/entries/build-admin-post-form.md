---
slug: build-admin-post-form
title: "How to handle an admin form with admin-post.php"
type: guide
status: released
wordpress:
  min: "6.4"
source: "https://developer.wordpress.org/reference/hooks/admin_post_action/"
summary: "A form that is not a setting posts to admin-post.php with a hidden action field; the handler on admin_post_{action} checks the nonce and the capability, sanitizes, saves and redirects."
fix: "Post to admin-post.php, then call check_admin_referer(), current_user_can(), sanitize each field, save, wp_safe_redirect() and exit."
aliases: ["admin form", "handle form submission", "process form", "save form data", "post form", "admin_post", "admin-post.php", "form handler", "submit a form", "save data from a form"]
updated: 2026-12-20
---

## Why

The form sends `action` as a hidden field and `admin-post.php` runs `admin_post_{action}` for logged-in users (`admin_post_nopriv_{action}` for visitors). Three checks come first, in this order: the capability proves the user may do this, the nonce proves the request came from your form, and sanitizing makes the value safe to store. A nonce alone is not permission, because every logged-in user can get one. End with `wp_safe_redirect()` and `exit`, so a reload does not send the form twice. Add a result argument to the redirect and print it with `wp_admin_notice()`, so people see that it worked or why not (see the guide on notices). `add_query_arg()` does not encode values: wrap text from a request in `rawurlencode()`. Read request values with `isset()` and `wp_unslash()`; `sanitize_text_field()` turns an array into an empty string.

## Right

```php
<?php
function acme_render_form() {
	?>
	<form method="post" action="<?php echo esc_url( admin_url( 'admin-post.php' ) ); ?>">
		<input type="hidden" name="action" value="acme_save">
		<?php wp_nonce_field( 'acme_save' ); ?>
		<input type="text" name="name" value="<?php echo esc_attr( get_option( 'acme_name' ) ); ?>">
		<?php submit_button(); ?>
	</form>
	<?php
}

add_action( 'admin_post_acme_save', 'acme_save' );
function acme_save() {
	if ( ! current_user_can( 'manage_options' ) ) {
		wp_die( esc_html__( 'You are not allowed to do this.', 'acme' ), '', array( 'response' => 403 ) );
	}
	check_admin_referer( 'acme_save' );
	$name = isset( $_POST['name'] ) ? sanitize_text_field( wp_unslash( $_POST['name'] ) ) : '';
	update_option( 'acme_name', $name );
	wp_safe_redirect( add_query_arg( 'acme_saved', '1', admin_url( 'options-general.php?page=acme' ) ) );
	exit;
}
```

## Test

Send the request as a subscriber, then without the nonce, then with `name[]=x`. Each of the first two must end in a 403 answer and the option must stay unchanged. The array must not cause a fatal error.

## Applies to

Forms in the admin area and front end forms for logged-in users. For a setting that belongs on a Settings page use the Settings API instead. Visitors who are not logged in need `admin_post_nopriv_{action}` and a decision about what they may do.
