---
slug: i18n-function-missing-text-domain
title: "Translation function without a literal text domain"
type: guide
status: released
wordpress:
  min: "2.8"
source: "https://developer.wordpress.org/plugins/internationalization/how-to-internationalize-your-plugin/"
summary: "Every translation call in a plugin needs the plugin's text domain as a string literal, never a variable or constant."
fix: "Pass the Text Domain from the plugin header as a quoted string, for example __( 'Save', 'acme-forms' )."
aliases: ["translation", "text domain missing", "i18n", "translation not working", "translate plugin", "translatable", "make text translatable", "localization", "internationalization", "l10n"]
signals:
  - match: '(?<![>:])\b(?:__|_e|esc_html__|esc_attr__|esc_html_e|esc_attr_e)\s*\(\s*(?:''[^'']{1,200}''|"[^"]{1,200}")\s*\)'
    class: context
    language: php
    condition: "Is the string the plugin's own, and not a WordPress core string that is meant to use the default domain?"
  - match: '(?<![>:])\b(?:__|_e|esc_html__|esc_attr__|esc_html_e|esc_attr_e)\s*\(\s*(?:''[^'']{1,200}''|"[^"]{1,200}")\s*,\s*\$\w+\s*\)'
    class: certain
    language: php
updated: 2026-12-20
---

## Why

Without a domain, a call falls back to the `default` domain. WordPress then looks for the string in core's translations, not in the plugin's language files, and the text stays in English. The text domain must match the `Text Domain` header and the plugin slug. The Plugin Handbook says not to use variables or constants for the domain: the tools that build the `.pot` file read the source and cannot resolve a variable, so those strings are never extracted, even though the call works at runtime.

## Wrong

```php
<?php
$domain = 'acme-forms';
echo esc_html__( 'Settings saved.' );
echo esc_html__( 'Save', $domain );
```

## Right

```php
<?php
echo esc_html__( 'Settings saved.', 'acme-forms' );
echo esc_html__( 'Save', 'acme-forms' );
```

## Test

Generate the translation template for the plugin and confirm that both strings appear in it. Switch the site language to one that has a translation file and check that the strings show up translated.

## Applies to

All gettext calls in plugin code: `__()`, `_e()`, `_x()`, `_n()` and their escaping variants. Core's own strings in a plugin, such as the word "Settings" from the admin menu, may use the default domain on purpose.
