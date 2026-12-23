---
slug: block-theme-templates-are-html-files
title: "Block theme templates are .html files with the template hierarchy names"
type: ai-mistake
status: released
wordpress:
  min: "5.9"
source: "https://developer.wordpress.org/themes/templates/template-hierarchy/"
summary: "A block theme uses the same hierarchy names as a classic theme, but as .html files in templates/. A .php file in templates/ is not found, and the most specific name wins before page, singular and index."
fix: "Name files templates/single-{post_type}.html, page-{slug}.html, front-page.html and so on; keep templates/index.html as the fallback."
aliases: ["templates folder php", "single.html", "page.html", "front-page.html", "archive.html", "404.html", "template hierarchy block theme", "singular.html", "home.html", "search.html"]
updated: 2026-12-20
---

## Why

An AI that knows the classic names writes `templates/single.php` or `page-about.php` in a block theme. Core collects the template files with `_get_block_templates_paths()` and a pattern that only matches names ending in `.html`, so a PHP file in `templates/` is not found as a block template. This is about the `templates` folder only: `WP_Theme::get_page_templates()` still reads PHP files with a `Template Name:` header in the theme folder and one level below, so also in `templates/`, and those stay selectable for pages.

The names follow the classic hierarchy; see `classic-theme-template-hierarchy-filenames` for the rule. In `get_template_hierarchy()` (`block-template-utils.php`), a slug like `page-about` falls back to `page`, then `singular`, then `index`. `single-book` falls back to `single`, then `singular` and `index`. `front-page` is followed by `home` and `index`. A custom template, one whose slug is not a default type, falls back to `page`, `singular` and `index`. Archive types such as `author`, `category`, `tag`, `taxonomy` and `date` fall back to `archive`.

On the front end, the loader asks for `front-page` first (`template-loader.php`). If the theme has no such template, it goes on with the other conditions, so a static page used as the front page ends up with the page templates.

A file in `templates/` with a name outside these types is a custom template; it needs an entry in `customTemplates` to get a title, see `block-theme-custom-templates`. Put the files directly in `templates/` and keep them flat: core would give a file in a subfolder a slug that contains the folder name. A template saved in the Site Editor hides the file, see `block-theme-database-template-wins-over-file`.

## Wrong

```bash
touch templates/index.php templates/single.php templates/page-about.php
```

## Right

```bash
touch templates/index.html templates/single.html templates/page-about.html
```

## Test

With the Wrong files, `templates/` holds no `.html` file, so `wp_is_block_theme()` is false and core finds no block template. With the Right files, `wp_is_block_theme()` is true and the Site Editor lists Single Posts and the About page template. Rename `page-about.html` to `page-about.php`: the About page then uses the `page`, `singular` or `index` template instead.

## Applies to

Block themes. The classic names for PHP templates are in `classic-theme-template-hierarchy-filenames`.
