---
slug: unescaped-request-output
title: "Value from the request printed without escaping"
type: ai-mistake
status: released
wordpress:
  min: "3.6"
source: "https://developer.wordpress.org/apis/security/escaping-data/"
summary: "A value from $_GET, $_POST, $_REQUEST or $_COOKIE that is echoed directly is reflected XSS; escape it at output with the function for its context."
fix: "Wrap the value in esc_html(), esc_attr() or esc_url() right where it is printed."
aliases: ["XSS", "Cross-Site-Scripting", "escape output", "esc_html", "reflected XSS", "echo $_GET", "output safely", "user input in html", "print user input"]
signals:
  - match: '\b(?:echo|print|printf|vprintf)\b(?:[^;]{0,150}?[.,?:]\s*)?\(?\s*(?:(?:wp_unslash|sanitize_text_field)\s*\(\s*){0,2}\$_(?:GET|POST|REQUEST|COOKIE)\s*\['
    class: context
    language: php
    condition: "Is the printed request value neither escaped with esc_html(), esc_attr() or esc_url() nor cast to a number?"
  - match: '(?:\becho|(?<!>)\bprint|<\?=)[\s(]{0,20}\$_(?:GET|POST|REQUEST|COOKIE)\s*(?:\[[^\]\n]{1,80}\]\s*){1,4}(?=[;,.]|\)\s*;|\?\?|\?>)'
    class: certain
    language: php
    stripStrings: true
  - match: '\b(?:echo|print)[\s(]{0,20}(?:''[^''\n]{0,80}''|"[^"\n]{0,80}")\s*\.\s*\$_(?:GET|POST|REQUEST|COOKIE)\s*(?:\[[^\]\n]{1,80}\]\s*){1,4}(?=[;,.]|\)\s*;|\?\?|\?>)'
    class: certain
    language: php
  - match: '\b(?:echo|print)[\s(]{0,20}"[^"\n]{0,120}?(?<!\\|\[\s{0,3})\$_(?:GET|POST|REQUEST|COOKIE)\b'
    class: certain
    language: php
  - match: '\b(?:printf|vprintf)\s*\(\s*''[^''\n]{0,120}''\s*,\s*\$_(?:GET|POST|REQUEST|COOKIE)\b'
    class: context
    language: php
    condition: "Does the format string print HTML with the value unescaped?"
  - match: '\b(?:get_option|get_theme_mod|get_post_meta|get_user_meta|get_term_meta)\s*\([^;]{0,120};[\s\S]{0,300}?\b(?:value|href|src|title|alt|content|placeholder|class|id|name|data-[\w-]{1,60})=\\?[''"]{1,3}\s*\.\s*\$\w+\s*\.\s*\\?[''"]{1,3}'
    class: context
    language: php
    condition: "Is the stored value printed inside an HTML attribute without esc_attr() or esc_url()?"
    unless: '\besc_(?:attr|url)\s*\('
    unlessIn: function
  - match: '\b(?:value|href|src|title|alt|content|placeholder|class|id|name|data-[\w-]{1,60})=\\?[''"]{1,3}\s*\.\s*(?:get_option|get_theme_mod|get_post_meta|get_user_meta)\s*\([^;]{0,100}\)\s*\.\s*\\?[''"]{1,3}'
    class: context
    language: php
    condition: "Is the stored value printed inside an HTML attribute without esc_attr() or esc_url()?"
updated: 2026-12-20
---

## Why

A request value can hold markup or script. Printed as it is, a link such as `?s=<script>...</script>` runs in the visitor's browser. Sanitizing on input does not remove this duty: the value is also stored and reused elsewhere, so escaping happens late, at the point of output, with the function for that spot. `esc_html()` is for text between tags, `esc_attr()` for attribute values, `esc_url()` for `href` and `src`. Request values also carry added slashes, so `wp_unslash()` comes first.

## Wrong

```php
<?php
echo '<h1>Results for ' . $_GET['s'] . '</h1>';
echo $_GET['message'];
```

## Right

```php
<?php
echo '<h1>Results for ' . esc_html( wp_unslash( $_GET['s'] ?? '' ) ) . '</h1>';
echo esc_html( wp_unslash( $_GET['message'] ?? '' ) );
```

## Test

Open the page with `<script>alert(1)</script>` as the parameter value. The page must show the text itself and run nothing. Check the page source: the angle brackets appear as `&lt;` and `&gt;`.

## Applies to

Any PHP that prints a request value in a template, shortcode, admin page or AJAX answer. Values passed through `absint()` or an integer cast are numbers and safe to print.
