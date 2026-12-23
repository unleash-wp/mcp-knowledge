---
slug: price-and-quantity-from-the-request
title: "Price or amount taken from the request, and a negative quantity hidden by absint()"
type: security
status: released
topic: untrusted-input
wordpress: {}
source: "https://developer.wordpress.org/reference/functions/absint/"
summary: "A price or total sent by the browser can be changed by the sender, and absint() turns -3 into 3 instead of refusing it."
fix: "Look up the price on the server, validate quantity against a range and refuse values outside it, and compute the total in whole cents."
aliases: ["price from POST", "hidden price field", "total from request", "negative quantity", "cart manipulation", "absint negative", "order total client side", "checkout amount", "cents integer"]
updated: 2026-12-20
---

## Why

Everything in `$_POST`, `$_GET` and a JSON body is chosen by the sender, including a hidden `price` field that your own page filled in. A total or price that the server accepts from there can be set to 1. The server owns the price: read it from the product, apply a coupon on the server and compute the total only after the quantity is validated. `absint()` is a sanitizer, not a check. It returns `abs( (int) $value )`, so `-3` becomes `3` and the request goes through, and `'abc'` becomes `0`. For a quantity, cast to an integer and test the range, then answer with an error when it is outside. Keep money as an integer number of cents so that no rounding error shows up in a total.

## Wrong

```php
<?php
add_action( 'wp_ajax_acme_add_line', 'acme_add_line' );

function acme_add_line() {
	check_ajax_referer( 'acme_cart' );
	$qty   = absint( $_POST['qty'] ?? 0 );
	$price = (float) ( $_POST['price'] ?? 0 );
	acme_cart_add( absint( $_POST['product_id'] ?? 0 ), $qty, $price * $qty );
	wp_send_json_success();
}
```

## Right

```php
<?php
add_action( 'wp_ajax_acme_add_line', 'acme_add_line' );

function acme_add_line() {
	check_ajax_referer( 'acme_cart' );
	$product_id = absint( $_POST['product_id'] ?? 0 );
	$qty        = (int) ( $_POST['qty'] ?? 0 );
	if ( $qty < 1 || $qty > 99 || 'acme_product' !== get_post_type( $product_id ) || 'publish' !== get_post_status( $product_id ) ) {
		wp_send_json_error( array( 'message' => __( 'The order is not valid.', 'acme' ) ), 400 );
	}
	$price_cents = (int) get_post_meta( $product_id, '_acme_price_cents', true );
	acme_cart_add( $product_id, $qty, $price_cents * $qty );
	wp_send_json_success();
}
```

## Test

Send `qty=-3` and a changed `price`: the wrong version stores a line of 3 items at the posted price, the right version answers 400. Send `qty=2`: the total is twice the price stored in the product.

## Applies to

Carts, orders, donations, bookings and any code that charges or credits an amount. Payment provider callbacks must also compare the amount with the order stored on the server.
