---
slug: classic-script-dynamic-import-module-dependencies
title: "Classic script uses import() on a script module without module_dependencies"
type: ai-mistake
status: released
wordpress:
  min: "7.0"
source: "https://developer.wordpress.org/reference/functions/wp_register_script/"
summary: "WordPress prints the import map for the modules it knows are needed. A classic script that loads a module with import() must list it in module_dependencies and print in the footer or with defer."
fix: "Pass module_dependencies in the args of wp_register_script() together with in_footer set to true or strategy set to defer."
aliases: ["module_dependencies", "dynamic import", "import map", "Failed to resolve module specifier", "script module dependency", "wp_register_script_module"]
updated: 2026-12-20
---

## Why

Script modules are resolved through an import map that WordPress prints from the modules it knows to be needed. A classic script that calls `import( 'acme/chart' )` is not a dependency in that sense, so the module may be absent from the map and the browser reports `Failed to resolve module specifier`. Since WordPress 7.0 the `$args` of `wp_register_script()` take `module_dependencies` for this. The script must then print in the footer or use `defer`, otherwise it can run before the import map. WordPress calls `_doing_it_wrong()` when neither is set. `async` alone does not count.

## Wrong

```php
<?php
add_action( 'wp_enqueue_scripts', static function () {
	wp_register_script_module( 'acme/chart', plugins_url( 'chart.js', __FILE__ ), array(), '1.0.0' );
	wp_enqueue_script( 'acme-loader', plugins_url( 'loader.js', __FILE__ ), array(), '1.0.0', true );
} );
```

## Right

```php
<?php
add_action( 'wp_enqueue_scripts', static function () {
	wp_register_script_module( 'acme/chart', plugins_url( 'chart.js', __FILE__ ), array(), '1.0.0' );
	wp_enqueue_script(
		'acme-loader',
		plugins_url( 'loader.js', __FILE__ ),
		array(),
		'1.0.0',
		array(
			'in_footer'           => true,
			'module_dependencies' => array( 'acme/chart' ),
		)
	);
} );
```

## Test

Open the page source and look for the `<script type="importmap">` element. It must contain `acme/chart` when the loader is on the page. Without `module_dependencies`, and with no other module that needs it, the entry is missing and `import( 'acme/chart' )` fails in the console.

## Applies to

Classic scripts that load a script module at runtime. Script modules that import each other through `wp_register_script_module()` dependencies are handled without this argument. The argument needs WordPress 7.0.
