---
slug: hardcoded-api-keys-secrets
title: "API key or password written into plugin or theme code"
type: security
status: released
wordpress:
  min: "5.0"
source: "https://owasp.org/www-community/vulnerabilities/Use_of_hard-coded_password"
summary: "Keys, tokens and passwords must not be written into code that is committed or shipped, because everyone with the code or its history can read and reuse them."
fix: "Read the secret at runtime from a constant in wp-config.php or an environment variable, and rotate any key that was committed."
aliases: ["API key in code", "where to keep an API key", "store an API key safely", "password in code", "credentials", "secrets", "hardcoded credentials", "token in source code"]
signals:
  - match: '\b(?:sk_live_(?=[0-9A-Za-z]{0,60}\d)[0-9A-Za-z]{16,}|gh[pousr]_(?=[0-9A-Za-z]{0,60}\d)[0-9A-Za-z]{36,}|xkeysib-(?=[0-9a-f]{0,60}\d)[0-9a-f]{32,}-[0-9A-Za-z]{8,}|sk-proj-(?=[\w-]{0,60}\d)[\w-]{32,}|AKIA(?=[0-9A-Z]{0,16}\d)(?![0-9A-Z]{9}EXAMPLE)[0-9A-Z]{16}\b)|-----BEGIN (?:[A-Z]{2,10} )?PRIVATE KEY-----(?:\\[rn]|\s){0,8}[A-Za-z0-9+/=]{40}'
    class: certain
    language: php
  - match: '\b(?:sk_live_(?=[0-9A-Za-z]{0,60}\d)[0-9A-Za-z]{16,}|gh[pousr]_(?=[0-9A-Za-z]{0,60}\d)[0-9A-Za-z]{36,}|xkeysib-(?=[0-9a-f]{0,60}\d)[0-9a-f]{32,}-[0-9A-Za-z]{8,}|sk-proj-(?=[\w-]{0,60}\d)[\w-]{32,}|AKIA(?=[0-9A-Z]{0,16}\d)(?![0-9A-Z]{9}EXAMPLE)[0-9A-Z]{16}\b)|-----BEGIN (?:[A-Z]{2,10} )?PRIVATE KEY-----(?:\\[rn]|\s){0,8}[A-Za-z0-9+/=]{40}'
    class: certain
    language: js
  - match: '\bdefine\s*\(\s*[''"][A-Z0-9_]{0,60}(?:API_KEY|SECRET|TOKEN|PASSWORD)[A-Z0-9_]{0,60}[''"]\s*,\s*[''"][^''"]{8,200}[''"]'
    class: context
    language: php
    condition: "Does the file ship with a plugin or theme or get committed, and is it not the site's own wp-config.php?"
  - match: '\$[a-z_]{0,40}(?:api_key|secret|token|password)[a-z_0-9]{0,40}\s*=\s*[''"][^''"]{8,200}[''"]'
    flags: 'i'
    class: context
    language: php
    condition: "Is the string a real credential and not a placeholder or a test value?"
updated: 2026-12-24
---

## Why

A plugin or theme is copied to every customer and to every repository clone, so a key written into it belongs to everyone who gets the code. Deleting it later does not help, because it stays in version history, backups and release archives. WordPress itself keeps its database password and salts as constants in `wp-config.php`, which is not part of any plugin and can sit one directory above the web root. A secret that belongs to the site owner follows the same pattern: a constant in `wp-config.php`, an environment variable, or a settings field saved by the owner. A secret that was ever committed counts as leaked and has to be rotated at the provider.

## Wrong

```php
<?php
define( 'ACME_API_KEY', 'live-8f3k2j9d0s7a6h5g4d3s' );

function acme_api_headers() {
	return array( 'Authorization' => 'Bearer ' . ACME_API_KEY );
}
```

## Right

```php
<?php
function acme_api_headers() {
	$key = defined( 'ACME_API_KEY' ) ? ACME_API_KEY : (string) getenv( 'ACME_API_KEY' );
	if ( '' === $key ) {
		return new WP_Error( 'acme_no_key', 'The API key is not set.' );
	}
	return array( 'Authorization' => 'Bearer ' . $key );
}
```

## Test

Search the repository and its history for key prefixes of every service the code talks to, and for the words key, secret, token and password next to a quoted string. Any real hit means the key is revoked at the provider and replaced, not only removed from the code.

## Applies to

Code that is committed or distributed: plugins, themes, build scripts and example files. The site's own `wp-config.php` may hold its secrets as constants, as long as it stays out of version control and is readable only by the server.
