---
slug: wp-redirect-with-user-input-use-wp-safe-redirect
title: "Redirect to a URL taken from the request"
type: security
status: released
wordpress:
  min: "3.6"
source: "https://developer.wordpress.org/reference/functions/wp_safe_redirect/"
summary: "wp_redirect() sends the visitor to any host, so a URL from the request becomes an open redirect; wp_safe_redirect() only allows the site's own host and listed hosts."
fix: "Use wp_safe_redirect() for any URL that comes from the request, and call exit right after it."
aliases: ["Open Redirect", "secure redirect", "redirect_to", "wp_safe_redirect", "wp_redirect", "redirect", "redirect after login", "redirect user", "login_redirect", "logout_redirect", "wp_validate_redirect", "allowed_redirect_hosts", "open redirect after login"]
signals:
  - match: '\bwp_redirect\s*\(\s*(?:(?:esc_url_raw|wp_unslash|sanitize_text_field|sanitize_url)\s*\(\s*){0,3}\$_(?:GET|POST|REQUEST)\s*(?:\[[^\]\n]{1,80}\]\s*){1,4}(?=[,)]|\?\?)'
    class: certain
    language: php
  - match: '\bwp_redirect\s*\('
    class: context
    language: php
    condition: "Is the URL built from request data?"
    stripStrings: true
  - match: '\bwp_(?:safe_)?redirect\s*\([^;]{0,200}\)\s*;(?!\s*(?:exit|die)\b)'
    class: context
    language: php
    stripStrings: true
    condition: "Does the code stop right after the redirect with exit? Without it the rest of the request still runs."
updated: 2026-12-20
---

## Why

An attacker can send someone a link to your site with `redirect_to` pointing at a foreign site. If the code passes that value to `wp_redirect()`, the visitor lands on the other site after trusting yours. `esc_url_raw()` only cleans the URL and keeps the host. `wp_safe_redirect()` checks the target with `wp_validate_redirect()`: a host that is not the site's own or listed in the `allowed_redirect_hosts` filter is replaced by the fallback, `admin_url()` by default. Both functions only send a header, so `exit` must follow.

## Wrong

```php
<?php
wp_redirect( esc_url_raw( $_GET['redirect_to'] ) );
exit;
```

## Right

```php
<?php
$target = isset( $_GET['redirect_to'] ) && is_string( $_GET['redirect_to'] ) ? esc_url_raw( wp_unslash( $_GET['redirect_to'] ) ) : '';
wp_safe_redirect( $target ? $target : admin_url() );
exit;
```

## Test

Open the handler with `redirect_to` set to an address on a different host. The browser must end up on the fallback page of your site, not on the other host.

## Applies to

Redirects whose target comes from the request, from stored data or from a filter. Redirects to a fixed URL built with `admin_url()` or `home_url()` are safe with either function. Redirects to a trusted external host use `wp_safe_redirect()` after adding that host with `allowed_redirect_hosts`. Add fixed host names only: adding the `$host` argument to the list allows every host. Core's `wp-login.php` sends `redirect_to` and the results of the `login_redirect` and `logout_redirect` filters through `wp_safe_redirect()`, but your own handler after login does not get that for free. To only check a URL, call `wp_validate_redirect( $url, $fallback )`.
