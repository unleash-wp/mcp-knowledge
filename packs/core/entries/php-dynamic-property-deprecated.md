---
slug: php-dynamic-property-deprecated
title: "Dynamic properties on a class are deprecated since PHP 8.2"
type: ai-mistake
status: released
wordpress: {}
source: "https://www.php.net/manual/en/migration82.deprecated.php"
summary: "Setting a property that the class does not declare raises a deprecation notice since PHP 8.2; plugin classes that collect data in properties created on the fly are the usual case."
fix: "Declare every property, use an array property for free-form data, or mark a legacy class with #[\\AllowDynamicProperties]."
aliases: ["Creation of dynamic property", "dynamic property deprecated", "AllowDynamicProperties", "php 8.2 deprecated property", "undeclared property", "stdClass dynamic property"]
updated: 2026-12-20
---

## Why

PHP lets code write `$this->settings = ...` even when the class has no `$settings` property. Since PHP 8.2 that logs "Creation of dynamic property is deprecated", and the plan is to make it an error later. It is common in older WordPress plugins: a class that fills `$this->loaded`, `$this->options` or a hook name in its constructor without declaring them. Subclasses of core classes are also affected when they add new fields. The attribute `#[\AllowDynamicProperties]` silences the notice for one class and its children, but it keeps the old habit, so it is a fallback for code you cannot change. `stdClass` and classes that implement `__set()` are not affected.

## Wrong

```php
<?php
class Acme_Loader {
	public function __construct() {
		$this->options = get_option( 'acme_options', array() ); // Not declared.
	}
}
```

## Right

```php
<?php
class Acme_Loader {
	private array $options;

	public function __construct() {
		$this->options = (array) get_option( 'acme_options', array() );
	}
}
```

## Test

On PHP 8.2 or later with `WP_DEBUG` on, create the object. The wrong class logs "Creation of dynamic property Acme_Loader::$options is deprecated"; the right one is silent. A typed property needs PHP 7.4, so check your plugin header.

## Applies to

Classes in plugins and themes on PHP 8.2 and later, including classes that extend WordPress core classes.
