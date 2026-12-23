---
slug: decoded-text-executed
title: "Decoded text that is run as code, or a function name taken from the request"
type: security
status: released
wordpress: {}
source: "https://www.php.net/manual/en/function.eval.php"
summary: "Code that decodes a string (base64_decode, gzinflate, str_rot13 and similar) and hands it to eval() or assert(), or that calls a function named by the request, hides what it does; honest plugins have no reason to hide their code."
fix: "Remove the call and read what the decoded text does. If you did not write it, treat the site as hacked: restore the files from a clean copy, change passwords and keys, and find how it got in."
aliases: ["backdoor", "obfuscated code", "base64 eval", "hacked site", "malware in plugin", "webshell", "gzinflate eval", "str_rot13 eval", "function name from request"]
signals:
  - match: '(?<![\w>$:])(?:eval|assert|create_function)\s*\(\s*(?:[\w\\]+\s*\(\s*){0,3}(?:base64_decode|gzinflate|gzuncompress|gzdecode|str_rot13|convert_uudecode|hex2bin|strrev)\s*\('
    flags: i
    class: certain
    language: php
    stripStrings: true
  - match: '\$_(?:GET|POST|REQUEST|COOKIE)\s*\[[^\]\n]{1,60}\]\s*\('
    class: certain
    language: php
    stripStrings: true
updated: 2026-12-20
---

## Why

Normal code says what it does. Text that is packed with `base64_decode()`, `gzinflate()` or `str_rot13()` and then run with `eval()` or `assert()` has one purpose: to stay unreadable. It is the usual shape of a backdoor in a hacked or pirated plugin. A call that takes the function name from a request value, a value of `$_POST` followed by an opening bracket, lets whoever sends the request choose the function, so it is just as open. This is not a malware scan: it finds these two shapes and nothing else. Other hiding places, such as a payload in an image or in the database, are not seen.

## Wrong

```php
<?php
eval( base64_decode( $packed ) );
```

## Right

```php
<?php
// Call a function you wrote, by name, with data you checked.
$result = acme_import_rows( $rows );
```

## Test

Search the project for `eval(`, `assert(` and the decode functions above. Every hit must be explained by a string you wrote. Compare the plugin files with a fresh download of the same version: a changed file is a warning.

## Applies to

All PHP code, in plugins, themes and the must-use folder. A site that shows this pattern in files nobody wrote needs a clean-up, not only a code change: see the WordPress hardening guide, section on restoring a hacked site.
