---
slug: classic-theme-wp-head-footer-body-open
title: "Classic theme without wp_head(), wp_body_open() and wp_footer()"
type: ai-mistake
status: released
wordpress:
  min: "5.2"
source: "https://developer.wordpress.org/themes/classic-themes/basics/including-css-javascript/"
summary: "A header.php or footer.php that leaves out wp_head(), wp_body_open() or wp_footer() prints no enqueued styles or scripts, no title tag, no admin bar and nothing that plugins add through those hooks."
fix: "Call wp_head() before the closing head tag, wp_body_open() right after the opening body tag and wp_footer() before the closing body tag, and put body_class() on the body tag."
aliases: ["wp_head missing", "wp_footer missing", "wp_body_open", "admin bar not showing", "scripts not loading theme", "header.php", "footer.php", "body_class", "plugin scripts missing in theme", "language_attributes"]
updated: 2026-12-20
---

## Why

Everything a plugin or core adds to a page goes through three hooks. `wp_head()` fires the action `wp_head`, and core attaches `wp_enqueue_scripts` to it at priority 1, so without the call no style or script that was enqueued is printed. The title tag, the admin bar styles and the SEO and analytics output of plugins also depend on it. `wp_body_open()` fires `wp_body_open`, which prints the admin bar and which plugins use for skip links and tag manager code; the admin bar is added to `wp_footer` as a fallback for themes without that call. `wp_footer()` prints footer scripts. It exists since 5.2.

A theme written from a hand-made HTML page often has none of them, and then the site looks right to the author but plugin features are missing. Add them to the layout files that make the document, usually `header.php` and `footer.php`.

## Wrong

```php
<?php
// header.php
?>
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<link rel="stylesheet" href="style.css">
</head>
<body>
```

## Right

```php
<?php
// header.php
?>
<!DOCTYPE html>
<html <?php language_attributes(); ?>>
<head>
	<meta charset="<?php bloginfo( 'charset' ); ?>">
	<meta name="viewport" content="width=device-width, initial-scale=1">
	<?php wp_head(); ?>
</head>
<body <?php body_class(); ?>>
<?php wp_body_open(); ?>
```

## Test

Log in and open the front end: the admin bar must show at the top of the page, not at the bottom (a bar at the bottom means `wp_body_open()` is missing) and `body` must carry classes such as `home` or `single`. Enqueue a test script with `wp_enqueue_scripts` and check that it is in the page source. Add `wp_footer()` before `</body>` in `footer.php`, otherwise footer scripts are missing.

## Applies to

Classic themes and hybrid themes with PHP templates. Block themes get these calls from the template canvas.
