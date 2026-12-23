---
slug: personal-data-without-exporter-and-eraser
title: "Plugin stores personal data but has no exporter or eraser"
type: guide
status: released
wordpress:
  min: "4.9.6"
source: "https://developer.wordpress.org/plugins/privacy/adding-the-personal-data-exporter-to-your-plugin/"
summary: "Data that a plugin keeps about a person, such as an email address in its own table, is not found by the WordPress export and erase tools unless the plugin registers an exporter and an eraser."
fix: "Register callbacks on wp_privacy_personal_data_exporters and wp_privacy_personal_data_erasers that look the person up by email address."
aliases: ["GDPR", "personal data exporter", "personal data eraser", "wp_privacy_personal_data_exporters", "Tools Export Personal Data", "privacy request", "privacy law", "erase personal data"]
contributors: ["WordPress Security Skills by Rizvi (MIT)"]
updated: 2026-12-20
---

## Why

The tools under Tools > Export Personal Data and Erase Personal Data call every registered exporter and eraser with the email address of the request. Core covers its own data: user profile, comments, sessions. A plugin that keeps data in a custom table, in post meta or in files is skipped silently, and the site owner who answers a privacy request sends an incomplete export or leaves the data behind. An exporter returns `data` and `done`. An eraser returns `items_removed`, `items_retained`, `messages` and `done`. Both are called page by page until `done` is `true`.

## Wrong

```php
<?php
function acme_save_lead( $email ) {
	global $wpdb;
	$wpdb->insert(
		$wpdb->prefix . 'acme_leads',
		array( 'email' => sanitize_email( $email ) ),
		array( '%s' )
	);
}
```

## Right

```php
<?php
add_filter(
	'wp_privacy_personal_data_exporters',
	static function ( $exporters ) {
		$exporters['acme-leads'] = array(
			'exporter_friendly_name' => __( 'Acme leads', 'acme' ),
			'callback'               => 'acme_export_leads',
		);
		return $exporters;
	}
);

add_filter(
	'wp_privacy_personal_data_erasers',
	static function ( $erasers ) {
		$erasers['acme-leads'] = array(
			'eraser_friendly_name' => __( 'Acme leads', 'acme' ),
			'callback'             => 'acme_erase_leads',
		);
		return $erasers;
	}
);

function acme_export_leads( $email_address, $page = 1 ) {
	global $wpdb;
	$rows = $wpdb->get_results( $wpdb->prepare( "SELECT id, created FROM {$wpdb->prefix}acme_leads WHERE email = %s", $email_address ) );
	$data = array();
	foreach ( $rows as $row ) {
		$data[] = array(
			'group_id'    => 'acme-leads',
			'group_label' => __( 'Leads', 'acme' ),
			'item_id'     => 'acme-lead-' . $row->id,
			'data'        => array(
				array(
					'name'  => __( 'Saved on', 'acme' ),
					'value' => $row->created,
				),
			),
		);
	}
	return array(
		'data' => $data,
		'done' => true,
	);
}

function acme_erase_leads( $email_address, $page = 1 ) {
	global $wpdb;
	$removed = $wpdb->delete( $wpdb->prefix . 'acme_leads', array( 'email' => $email_address ), array( '%s' ) );
	return array(
		'items_removed'  => (bool) $removed,
		'items_retained' => false,
		'messages'       => array(),
		'done'           => true,
	);
}
```

## Test

Save a lead with a test email address, then create an export request for that address under Tools > Export Personal Data. The downloaded file must contain the group "Leads". Create an erase request and run it: the row must be gone and the request report must say that items were removed.

## Applies to

Plugins that store data about a person outside the core tables: form entries, orders, subscribers, logs with email or IP addresses. Data that must be kept, for example for tax law, is reported with `items_retained` set to `true` and a message. Texts for the privacy policy page are added separately with `wp_add_privacy_policy_content()`.
