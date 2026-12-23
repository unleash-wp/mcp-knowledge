---
slug: build-connector
title: "How to register a connector for an external service"
type: guide
status: released
wordpress:
  min: "7.0"
source: "https://developer.wordpress.org/reference/functions/wp_get_connector/"
summary: "Register a connector on wp_connectors_init with a name, a type and an authentication method; core registers the key setting and shows it on the connectors screen, so you read it and never store it yourself."
fix: "On wp_connectors_init call $registry->register() with name, type and authentication.method, then read the key with get_option() on the setting name."
aliases: ["connector", "connectors screen", "wp_connectors_init", "register connector", "api key setting", "external service key", "third party api key", "wp_get_connector", "credentials setting"]
updated: 2026-12-20
---

## Why

Connectors are the core place where a site owner enters the credentials for an outside service. Register yours on `wp_connectors_init`; the registry is passed in. Required are a lowercase `id` (letters, digits, hyphens and underscores), a `name`, a `type` and an `authentication` array whose `method` is `api_key`, `application_password` or `none`. For the first two, core builds the option name `connectors_{type}_{id}_api_key` unless you give a `setting_name`, registers that setting for the REST API and masks the value in answers. Offer `constant_name` and `env_var_name` too, so hosts can keep the key out of the database. A connector of type `ai_provider` is skipped when AI is switched off. Read the key in that order: environment variable, constant, then `get_option()` on the setting name. Never print the key or send it to the browser.

## Right

```php
<?php
add_action(
	'wp_connectors_init',
	function ( WP_Connector_Registry $registry ) {
		$registry->register(
			'acme-spam',
			array(
				'name'           => __( 'Acme Spam Filter', 'acme' ),
				'description'    => __( 'Checks form entries against the Acme service.', 'acme' ),
				'type'           => 'spam_filtering',
				'authentication' => array(
					'method'          => 'api_key',
					'credentials_url' => 'https://example.com/account/keys',
					'setting_name'    => 'acme_spam_api_key',
					'constant_name'   => 'ACME_SPAM_API_KEY',
					'env_var_name'    => 'ACME_SPAM_API_KEY',
				),
			)
		);
	}
);

function acme_spam_key() {
	// The order core uses: environment, constant, database.
	$env = getenv( 'ACME_SPAM_API_KEY' );
	if ( $env ) {
		return $env;
	}
	if ( defined( 'ACME_SPAM_API_KEY' ) && is_string( ACME_SPAM_API_KEY ) && '' !== ACME_SPAM_API_KEY ) {
		return ACME_SPAM_API_KEY;
	}
	return (string) get_option( 'acme_spam_api_key', '' );
}
```

## Test

On 7.0 or later open the connectors screen and check that the connector is listed. Save a key and confirm that the REST answer shows it masked. Set the environment variable, then the constant, and check that `acme_spam_key()` returns each in turn. Run on a site older than 7.0: the action never fires and nothing breaks.

## Applies to

Plugins that need a key or an application password for an outside service. The registry and the screen exist from 7.0 (application passwords as a method from 7.1). The connector does not call the service: that part is your code, with the HTTP API and a timeout.
