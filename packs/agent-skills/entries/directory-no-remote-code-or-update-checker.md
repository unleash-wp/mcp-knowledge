---
slug: directory-no-remote-code-or-update-checker
title: "Directory plugin that loads scripts from a CDN or updates itself"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/"
summary: "A WordPress.org plugin ships its own JavaScript and CSS, may use a third party CDN only for fonts unless it is a documented service, and may not install or update code from other servers."
fix: "Bundle scripts and styles in the plugin and leave updates to WordPress.org."
aliases: ["Guideline 8", "CDN Script", "remote JavaScript", "Update Checker", "self update", "iframe admin", "external scripts", "wp_enqueue_script CDN"]
signals:
  - match: '\bwp_(?:enqueue|register)_script\s*\(\s*[''"][^''"]+[''"]\s*,\s*[''"](?:https?:)?//'
    class: context
    language: php
    condition: "the host is a CDN or file host for library code and not a service the plugin documents in its readme"
updated: 2026-12-20
---

## Why

Guideline 8 forbids executing outside code in a plugin when it is not acting as a documented service. Its examples are serving updates or installing plugins, themes or add-ons from servers other than WordPress.org, installing premium versions of the same plugin, calling third party CDNs for reasons other than fonts, and connecting admin pages with iframes. All JavaScript and CSS that is not part of a service has to be included locally. The review team's list of common issues adds that plugins must not carry an update checker and must not interfere with the built in updater.

A script loaded from a CDN also changes under the plugin's feet, so a compromised or changed file reaches every site that uses the plugin.

## Wrong

```php
<?php
wp_enqueue_script( 'acme-admin', 'https://cdn.example.com/acme/admin.js', array(), '1.0', true );
```

## Right

```php
<?php
wp_enqueue_script( 'acme-admin', plugins_url( 'assets/js/admin.js', __FILE__ ), array(), ACME_VERSION, true );
```

## Test

Load the plugin screens with the network panel open. Every script and style must come from the site itself, with fonts as the only exception. Search the code for update hooks that contact other servers.

## Applies to

Plugins hosted on WordPress.org. A plugin that is an interface to a documented service may load that service's embed scripts when the user has consented and the readme describes it.
