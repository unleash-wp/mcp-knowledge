---
slug: i18n-variables-placeholders-and-translator-comments
title: "Variables inside translatable strings, and placeholders without a translators comment"
type: ai-mistake
status: released
wordpress:
  min: "2.8"
source: "https://developer.wordpress.org/plugins/internationalization/how-to-internationalize-your-plugin/"
summary: "A translatable string must be a fixed literal. Put values in with placeholders and printf(), number them when there are several, and add a translators comment before the call."
fix: "Use a literal with %s or %1$s placeholders, pass the values to printf() or sprintf(), and put a comment starting with translators: directly before the call."
aliases: ["translators comment", "placeholder in translatable string", "variable in __()", "string concatenation translation", "numbered placeholders", "_n plural", "I18n sniff", "NonSingularStringLiteral", "MissingTranslatorsComment", "UnorderedPlaceholders", "translate string with variable", "printf __ placeholder"]
updated: 2026-12-20
---

## Why

Translation files are built by reading the source code, so the text in the call is the key. A string like `"Your city is $city."` reaches translators as that exact text with the variable name in it, while at run time the call receives `"Your city is London."`, which no translation matches. The same is true for joining pieces: `__( 'Your city is ' ) . $city` gives translators fragments, and many languages need a different word order.

Write one sentence with placeholders and fill it with `printf()` or `sprintf()`. With more than one placeholder use numbered ones such as `%1$s` and `%2$s` so a translation can swap them; the string must then be in single quotes, or PHP reads `$s` as a variable. A comment that starts with `translators:` and is the last comment before the call tells translators what each placeholder means. Plugin Check and the coding standards report a call whose string holds a variable (`InterpolatedVariable`), a placeholder without a translators comment (`MissingTranslatorsComment`) and a string that is not a literal (`NonSingularStringLiteral`).

For counts use `_n()` with the singular and the plural text, the number and the domain, and print the number with `number_format_i18n()`. Avoid HTML tags and URLs inside the string unless they must change per language. Every call still needs the text domain as a literal; see `i18n-function-missing-text-domain`.

## Wrong

```php
<?php
echo esc_html( __( "Your city is $city, zip $zip.", 'acme-forms' ) );
echo esc_html( __( 'Found ', 'acme-forms' ) . $count . __( ' items', 'acme-forms' ) );
```

## Right

```php
<?php
printf(
	/* translators: 1: Name of a city, 2: ZIP code. */
	esc_html__( 'Your city is %1$s, zip %2$s.', 'acme-forms' ),
	esc_html( $city ),
	esc_html( $zip )
);
printf(
	esc_html(
		/* translators: %s: Number of items. */
		_n( 'Found %s item.', 'Found %s items.', $count, 'acme-forms' )
	),
	esc_html( number_format_i18n( $count ) )
);
```

## Test

Run Plugin Check or PHPCS with the WordPress standard on both versions: the first Wrong line is reported for the variable in the string, and the Right code is clean. The second Wrong line is not reported by a tool but gives translators two fragments; compare it with the Right code in the `.pot` file. Then run `wp i18n make-pot` on the Right code and open the file: each sentence is there once, with its placeholders as written.

## Applies to

All gettext functions: `__()`, `_e()`, `_x()`, `_n()` and the `esc_html__()` family. A string that is a plain sentence without placeholders needs no comment.
