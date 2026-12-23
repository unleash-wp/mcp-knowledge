---
slug: race-on-limited-resource
title: "Coupon, stock or credit that is read, checked and then written in separate steps"
type: security
status: released
topic: database
wordpress: {}
source: "https://developer.wordpress.org/reference/classes/wpdb/query/"
summary: "Two requests at the same time both read 'one use left', both pass the check and both write; the limit is exceeded."
fix: "Do check and change in one conditional UPDATE and read the number of affected rows to see who won."
aliases: ["race condition", "double spend", "coupon used twice", "limited stock", "redeem code twice", "atomic update", "check then update", "wpdb query rows affected", "concurrent requests", "get_post_meta then update_post_meta", "TOCTOU", "add_option as lock", "duplicate order", "double submit", "unique key order reference", "INSERT IGNORE lock"]
updated: 2026-12-20
---

## Why

Code that reads a counter, compares it and writes the new value in three steps has a gap between the steps. A web server handles requests in parallel, so a visitor who sends the same request twice, or a script that sends twenty, can pass the check several times before any of them writes. This hits coupons, stock, seats, credits and one-time links. The database can do check and change in one statement: `UPDATE ... SET used = used + 1 WHERE id = %d AND used < max_uses`. `$wpdb->query()` returns the number of affected rows, so `1` means this request got the last use and `0` means it did not. Core uses the same idea for its upgrade lock: `WP_Upgrader::create_lock()` runs `INSERT IGNORE` on the unique option name, so only one process gets the lock. `update_post_meta()` with `$prev_value` is no safe guard for a counter: it adds the old value to the condition only when that value is not empty, so a stored `0` or empty string is not compared (`meta.php`). A limited resource belongs in a table with its own columns, where the same `WHERE` can also hold other conditions such as an expiry date.

## Wrong

```php
<?php
function acme_redeem_coupon( $coupon_id ) {
	$used = (int) get_post_meta( $coupon_id, 'acme_used', true );
	$max  = (int) get_post_meta( $coupon_id, 'acme_max', true );
	if ( $used >= $max ) {
		return false;
	}
	update_post_meta( $coupon_id, 'acme_used', $used + 1 );
	return true;
}
```

## Right

```php
<?php
function acme_redeem_coupon( $coupon_id ) {
	global $wpdb;
	$rows = $wpdb->query(
		$wpdb->prepare(
			'UPDATE %i SET used = used + 1 WHERE id = %d AND used < max_uses',
			$wpdb->prefix . 'acme_coupons',
			$coupon_id
		)
	);
	return 1 === $rows;
}
```

## Test

Create a coupon with `max_uses` 1 and send ten redeem requests at the same time, for example with `xargs -P 10 curl`. Exactly one must return true; with the wrong version several do.

## Applies to

Any limit that visitors can reach in parallel. The caller still checks the nonce and who may redeem. `add_option()` is no lock: it reads the option first and then runs `INSERT ... ON DUPLICATE KEY UPDATE` (`option.php`), so two parallel calls can both succeed. `add_post_meta()` with `$unique` also checks before it inserts (`meta.php`). For a lock, use `INSERT IGNORE` on the option name and read the affected rows, as `WP_Upgrader::create_lock()` does, and give the lock an expiry: store the time in the value, release it when the work ends or fails, and let a lock older than a timeout be taken over; for one order or coupon use per reference, add a UNIQUE key and treat the failed insert as already done. The `%i` placeholder needs WordPress 6.2 or later; before that, build the table name from `$wpdb->prefix` and a fixed string.
