---
slug: rest-application-passwords-https
title: "Application passwords are unavailable on plain HTTP"
type: guide
status: released
wordpress:
  min: "5.6"
source: "https://developer.wordpress.org/reference/functions/wp_is_application_passwords_available/"
summary: "Application passwords work only on HTTPS sites or sites with the local environment type, so external REST clients on a plain HTTP staging site get 401."
fix: "Serve the site over HTTPS, or set WP_ENVIRONMENT_TYPE to local on a development machine."
aliases: ["Application Passwords", "Basic Auth REST", "REST 401 external", "wp_is_application_passwords_available", "WP_ENVIRONMENT_TYPE"]
updated: 2026-12-20
---

## Why

Application passwords travel in a Basic Auth header, so WordPress offers them only when `is_ssl()` is true or `wp_get_environment_type()` returns `local`. On any other site the profile section is missing and requests that carry such a password are treated as anonymous. Forcing the `wp_is_application_passwords_available` filter to true on a production site sends credentials in clear text.

## Right

```bash
curl --user "editor:abcd EFGH 1234 ijkl MNOP 6789" \
  "https://example.com/wp-json/wp/v2/posts?context=edit"
```

## Test

On the HTTPS site, create a password in the user profile and call a route that needs a logged-in user; expect 200. On a plain HTTP staging copy the profile section must be absent. Revoke the password and expect 401.

## Applies to

External clients, scripts and automation that talk to the REST API. Browser code on the same site uses cookie authentication with a nonce.
