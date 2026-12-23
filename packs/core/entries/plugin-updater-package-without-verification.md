---
slug: plugin-updater-package-without-verification
title: "Own plugin updater that installs a downloaded package without checking a signature"
type: security
status: released
topic: plugin-basics
wordpress: {}
source: "https://developer.wordpress.org/reference/hooks/upgrader_pre_download/"
summary: "Core compares only an optional Content-MD5 header for plugin updates, so an updater that takes the package address from a remote answer and installs whatever comes back runs any code the server or the network path delivers."
fix: "Accept only an HTTPS package on your own host and verify a detached Ed25519 signature of the file with a public key inside the plugin, in upgrader_pre_download, before WordPress installs it."
aliases: ["custom updater", "plugin update server", "pre_set_site_transient_update_plugins", "update_plugins_hostname", "upgrader_pre_download", "download_url", "verify_file_signature", "verify_file_md5", "wp_signature_hosts", "wp_trusted_keys", "package url from json", "sodium_crypto_sign_verify_detached"]
updated: 2026-12-20
---

## Why

An update is code that runs with the rights of the site. A plugin that offers its own updates reads a package address from a remote answer and hands it to WordPress. The upgrader does little checking for you. `WP_Upgrader::run()` calls `download_package()` with signature checking off (`class-wp-upgrader.php:880`), and `download_url()` compares only a `Content-MD5` header, when the server sends one. `verify_file_signature()` only runs when the caller asks for it, which plugin updates never do, and then only for the hosts in `wp_signature_hosts` and the WordPress.org keys of `wp_trusted_keys()`; adding your own host or key there changes nothing for plugin updates. Without your own check, a hijacked update server runs code on every site. Keep the private key off the server, ship only the public key, and verify in the `upgrader_pre_download` filter, which runs before the file is unpacked. Sign a message, not only the zip: plugin slug, version and the SHA-256 of the file. Otherwise an old, validly signed and vulnerable zip, or the zip of another plugin signed with the same key, passes the check. The file waits in the temp folder between the check and the unpacking, where another account on a shared server may change it, so keep the window short. Plan key change and revocation before release.

## Wrong

```php
<?php
add_filter(
	'pre_set_site_transient_update_plugins',
	function ( $transient ) {
		$info = json_decode( wp_remote_retrieve_body( wp_remote_get( 'http://updates.example.com/acme.json' ) ) );
		if ( $info && version_compare( $info->version, ACME_VERSION, '>' ) ) {
			$transient->response['acme/acme.php'] = (object) array(
				'slug'        => 'acme',
				'plugin'      => 'acme/acme.php',
				'new_version' => $info->version,
				'package'     => $info->package,
			);
		}
		return $transient;
	}
);
```

## Right

```php
<?php
const ACME_UPDATE_PUBLIC_KEY = 'QUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUE='; // Your own Ed25519 public key, base64.

add_filter( 'upgrader_pre_download', 'acme_verified_download', 10, 4 );

function acme_verified_download( $reply, $package, $upgrader, $hook_extra ) {
	if ( ( $hook_extra['plugin'] ?? '' ) !== 'acme/acme.php' ) {
		return $reply;
	}
	// The update check stored the signature it got with the version in the update answer.
	$update = get_site_transient( 'update_plugins' )->response['acme/acme.php'] ?? null;
	if ( ! $update || empty( $update->acme_signature ) || $package !== $update->package
		|| ! version_compare( $update->new_version, ACME_VERSION, '>' ) ) {
		return new WP_Error( 'acme_no_update', __( 'The update could not be verified and was not installed.', 'acme' ) );
	}
	if ( 'https' !== wp_parse_url( $package, PHP_URL_SCHEME ) || 'updates.example.com' !== wp_parse_url( $package, PHP_URL_HOST ) ) {
		return new WP_Error( 'acme_package_url', __( 'The update package address is not trusted.', 'acme' ) );
	}
	$file = download_url( $package );
	if ( is_wp_error( $file ) ) {
		return $file;
	}
	$message = 'acme|' . $update->new_version . '|' . hash_file( 'sha256', $file );
	try {
		$signature = sodium_base642bin( $update->acme_signature, SODIUM_BASE64_VARIANT_ORIGINAL );
		$key       = sodium_base642bin( ACME_UPDATE_PUBLIC_KEY, SODIUM_BASE64_VARIANT_ORIGINAL );
		$valid     = SODIUM_CRYPTO_SIGN_BYTES === strlen( $signature )
			&& sodium_crypto_sign_verify_detached( $signature, $message, $key );
	} catch ( SodiumException $e ) {
		$valid = false;
	}
	if ( ! $valid ) {
		wp_delete_file( $file );
		return new WP_Error( 'acme_bad_signature', __( 'The update could not be verified and was not installed.', 'acme' ) );
	}
	return $file;
}
```

## Test

Release a package whose `.sig` was made with another key, or change one byte of the zip: the update must stop with the error and leave the old version in place. An older, validly signed package must be refused. A package on `http://` or another host must be refused before download.

## Applies to

Plugins and themes that update themselves from their own server. The signature covers the text `slug|version|sha256`, so it stays valid for exactly that file and version. The signature alone does not protect against an old signed package. Plugins listed on WordPress.org must not bring their own updater at all (see `directory-no-remote-code-or-update-checker`).
