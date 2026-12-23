---
slug: php-implicit-nullable-parameter-deprecated
title: "A parameter typed with a default of null but no question mark is deprecated since PHP 8.4"
type: ai-mistake
status: released
wordpress: {}
source: "https://www.php.net/manual/en/migration84.deprecated.php"
summary: "function f( string $a = null ) marks $a as implicitly nullable, which PHP 8.4 reports as deprecated; the type must say so."
fix: "Write ?string $a = null, or string|null $a = null, in every signature."
aliases: ["Implicitly marking parameter as nullable", "implicit nullable deprecated", "php 8.4 nullable parameter", "default null type", "?string = null"]
updated: 2026-12-20
---

## Why

In older PHP a typed parameter with a default of null silently accepted null. PHP 8.4 deprecates this shortcut: the notice reads "Implicitly marking parameter $a as nullable is deprecated, the explicit nullable type must be used instead". It is raised when the file is compiled, so it appears once per request for every file that contains such a signature, even if the function is never called. Plugins that ship their own copy of a library with old signatures show it in the log, and a notice before headers are sent can also break redirects. Models trained on older code write the short form often, for hook callbacks and helper methods alike.

## Wrong

```php
<?php
function acme_render( string $title = null, array $args = null ) {
	return $title ?? '';
}
```

## Right

```php
<?php
function acme_render( ?string $title = null, ?array $args = null ) {
	return $title ?? '';
}
```

## Test

Run `php -l` on the file, or load the plugin on PHP 8.4 with `WP_DEBUG` on. The wrong signature reports the deprecation for each parameter; the right one is silent. The question mark form works from PHP 7.1, so it is safe for WordPress 7.x.

## Applies to

Every function, method and closure signature in plugins and themes on PHP 8.4 and later, and in bundled libraries.
