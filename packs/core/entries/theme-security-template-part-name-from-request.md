---
slug: theme-security-template-part-name-from-request
title: "get_template_part or include with a name taken from the request"
type: ai-mistake
status: released
wordpress:
  min: "5.0"
source: "https://developer.wordpress.org/reference/functions/get_template_part/"
summary: "get_template_part() and locate_template() join the names you pass into a PHP file path. When the name comes from the URL, a visitor chooses which file is run. Map the request value to a fixed list of names instead."
fix: "Check the value against an array of allowed names with in_array() and strict true, or map it with a lookup, and pass only the mapped name to get_template_part()."
aliases: ["get_template_part from request", "locate_template $_GET", "include theme file from url", "dynamic template part", "load template by parameter", "local file inclusion theme", "template name from query var", "get_template_part variable"]
updated: 2026-12-20
---

## Why

`get_template_part( $slug, $name )` builds the file `{slug}-{name}.php` and runs the first match it finds in the child theme, the parent theme and the theme compatibility folder. If the value comes from the request, a visitor decides which part runs. Every part in the theme can then be reached, including debug parts, admin only parts and parts that expect other variables, and a part that prints data meant for a different page shows it. Core also checks template paths with `..` in them since 7.1.2, but that is a second safety net, not a reason to pass request values on. In a theme the mistake looks harmless: a `?view=` parameter that picks a layout. Compare the value with a list written in code and run only the name from that list, not the request value itself.

## Wrong

```php
<?php
// single-event.php
$view = isset( $_GET['view'] ) ? wp_unslash( $_GET['view'] ) : 'default';
get_template_part( 'parts/' . $view );
```

## Right

```php
<?php
// single-event.php
$views = array( 'default', 'compact', 'wide' );
$view  = isset( $_GET['view'] ) ? sanitize_key( wp_unslash( $_GET['view'] ) ) : 'default';
if ( ! in_array( $view, $views, true ) ) {
	$view = 'default';
}
get_template_part( 'parts/event', $view );
```

## Test

Add a part `parts/internal-notes.php` that prints a marker, then open the page with `?view=internal-notes` and `?view=compact`. The wrong version prints the marker. The right version shows the default layout for the first address and the compact layout for the second.

## Applies to

`get_template_part()`, `locate_template()`, `load_template()`, `include` and `require` in theme files and plugins. For the same mistake in plugin code see the entry on file paths built from request input.
