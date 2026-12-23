---
slug: plugin-review-list-entry-points
title: "Reviewing a plugin or theme for vulnerabilities, step 1: list every way in from outside"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/plugins/security/"
summary: "A review of a plugin or theme for vulnerabilities starts with a list of everything that takes outside input, because reading files top to bottom misses what can be reached."
fix: "Search plugin and theme code, including block.json files, for every place that takes outside input, write down who can reach each one, and start with those open to visitors."
aliases: ["review a plugin for vulnerabilities", "audit a theme", "is my plugin safe", "is my theme safe", "list entry points", "attack surface"]
updated: 2026-12-20
---

## Why

Almost every plugin flaw starts where outside data enters the code. WordPress has a set of such doors: request variables and the raw request body, `$_FILES` and imports, AJAX and `admin-post.php` actions, REST routes and fields, blocks with a `render_callback` or `render.php` (named in `block.json`), shortcodes, XML-RPC methods (`xmlrpc_methods`), abilities (`wp_register_ability`), WP-CLI commands, rewrite rules and `query_vars`, forms handled on `init` or `template_redirect`, cron callbacks, and PHP files that can be opened directly. A search for `$_POST` alone misses most of them. Handlers on `wp_ajax_nopriv_*` and `admin_post_nopriv_*` run for visitors who are not logged in, so they come first. Write one line per hit: file, hook or route, who can reach it (visitor, any user, editor, admin), what it reads, what it writes.

## Wrong

```bash
grep -rn '$_POST' .
```

## Right

```bash
grep -rnE 'wp_ajax_|admin_post_|register_rest_(route|field)|show_in_rest|add_shortcode|xmlrpc_methods|wp_register_ability|WP_CLI::add_command|render_callback|query_vars|template_redirect|add_rewrite_rule|wp_schedule_event|\$_(GET|POST|REQUEST|COOKIE|FILES|SERVER)|php://input' \
  --include='*.php' --include='block.json' --exclude-dir=vendor --exclude-dir=node_modules .
```

## Test

Compare the list with the search: every REST route, every `nopriv` hook, every shortcode, every block with a `render_callback` or `render.php`, every `$_FILES` use and every `add_command` call must have a line. Nothing may be left out because it "looks harmless".

## Applies to

Plugins and themes of any size, including code in `vendor/`, `includes/` and `inc/` that the main file loads. Next step: `plugin-review-check-each-entry-point`.
