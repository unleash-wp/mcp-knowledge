---
slug: global-symbol-without-plugin-prefix
title: "Global function, class, option or hook without a plugin prefix"
type: guide
status: released
wordpress:
  min: "5.0"
source: "https://developer.wordpress.org/plugins/plugin-basics/best-practices/"
summary: "Everything in the global namespace needs a unique plugin prefix, or a namespace, so that two plugins cannot define the same name."
fix: "Prefix functions, classes, options, transients and custom hooks with a unique string of at least four letters, or put code in a namespace."
aliases: ["prefix", "name collision", "Cannot redeclare", "prefix everything", "Namespace"]
signals:
  - match: '^function\s+(?:get|save|update|delete|init|register|render|process|handle|load|setup|add|remove|display|show)_\w+\s*\('
    flags: 'm'
    class: context
    language: php
    condition: "Is the file without a namespace, and does the name lack a prefix of its own?"
    unless: '(?:^|\n)[ \t]*namespace\s+\w'
    unlessIn: file
  - match: '^class\s+(?:Admin|Settings|Helper|Helpers|Utils|Plugin|Main|Core|Loader|Ajax|Frontend)\b'
    flags: 'm'
    class: context
    language: php
    condition: "Is the file without a namespace, and does the class name lack a prefix of its own?"
    unless: '(?:^|\n)[ \t]*namespace\s+\w'
    unlessIn: file
  - match: '\b(?:get|update|add)_option\s*\(\s*[''"](?:settings|options|version|data|config)[''"]'
    class: context
    language: php
    condition: "Does the option belong to this plugin and lack a prefix?"
updated: 2026-12-20
---

## Why

Plugins share one global namespace. If two plugins declare `get_settings()`, the second one stops the site with a "Cannot redeclare" fatal error. Options, transients, post types and custom hooks are also global names, and a namespace does not prefix them. The Plugin Handbook asks for a unique prefix of at least four letters, five is better, and not a common English word. A PHP namespace covers functions, classes and `const` constants. Names passed to `define()`, options, transients and hooks stay global and still need their own prefix.

## Wrong

```php
<?php
function get_settings() {
	return get_option( 'settings', array() );
}

class Admin {
}
```

## Right

```php
<?php
namespace Acme\Forms;

function get_settings() {
	return get_option( 'acme_forms_settings', array() );
}

class Admin {
}
```

## Test

Activate the plugin together with a second plugin that declares `get_settings()` and a class called `Admin`. The site must load without a fatal error, and the option names in the options table must start with the plugin prefix.

## Applies to

All code in the global scope of a plugin or theme. Methods and local variables need no prefix. Option, transient, hook and `define()` names need one wherever they are written.
