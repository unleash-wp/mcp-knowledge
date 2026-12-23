---
slug: classic-theme-textdomain
title: "Classic theme translations: Text Domain header, load_theme_textdomain() and literal domains"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/themes/classic-themes/functionality/localization/"
summary: "Core loads a theme's text domain before functions.php from the Text Domain and Domain Path headers of style.css, so load_theme_textdomain() is only needed when the headers are missing; every call to __() and its relatives needs the same literal domain."
fix: "Set Text Domain to the theme folder name and Domain Path to /languages in style.css, and pass that exact string, not a variable or constant, to every translation function."
aliases: ["load_theme_textdomain", "Text Domain header", "Domain Path", "theme translation", "__( 'text', 'domain' )", "languages folder theme", "make-pot", "textdomain constant", "translate theme string"]
updated: 2026-12-20
---

## Why

In the WordPress 7.2 source `wp-settings.php` calls `WP_Theme::load_textdomain()` for the child and the parent before it includes their `functions.php`. That method reads the `Text Domain` header and loads the files from the `Domain Path` folder, which is `/languages` when the header is empty. If the header is missing nothing is loaded, and the theme's strings stay in English even when language files exist. Inside the theme folder the files are named `{locale}.mo`, for example `languages/de_DE.mo`; the form `{domain}-{locale}.mo`, for example `acme-de_DE.mo`, is used only in the site's shared language folder (`WP_LANG_DIR`). A theme from wordpress.org also gets its language packs from the translation system.

The domain in `__( 'Read more', 'acme' )` must equal the header. Tools that extract strings, such as `wp i18n make-pot`, read the code as text and only find string literals, so `__( 'Read more', ACME_DOMAIN )` or a `$domain` variable is skipped, and the entry list stays empty.

Older versions do not load it for you, so a theme that supports them should call `load_theme_textdomain()` itself, on `after_setup_theme` or later, never earlier. If you need to load files from a custom folder, call `load_theme_textdomain( 'acme', get_template_directory() . '/lang' )` on `after_setup_theme`. A child theme that adds strings has its own domain and its own call.

## Right

```php
<?php
// style.css header: Text Domain: acme   Domain Path: /languages

// Only needed with a non-default folder:
add_action(
	'after_setup_theme',
	function () {
		load_theme_textdomain( 'acme', get_template_directory() . '/lang' );
	}
);

// In a template file, for example template-parts/more.php:
echo esc_html__( 'Read more', 'acme' );
```

## Test

Run `wp i18n make-pot . languages/acme.pot` in the theme folder and check that your strings are listed. Put a translated `de_DE.mo` in `languages/`, switch the site language and check the front end.

## Applies to

Classic themes and child themes. Block themes use the same headers.
