---
slug: media-library-infinite-scrolling-default
title: "Media Library infinite scrolling is on by default in 7.1 and a user can turn it off"
type: change
status: released
topic: admin-screens
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/07/23/media-library-infinite-scrolling-is-now-enabled-by-default-with-a-per-user-opt-out/"
summary: "Since WordPress 7.1 the media_library_infinite_scrolling filter starts at true, a profile checkbox stores infinite_scrolling as the string 'false' for users who opt out, and a hooked filter still wins over the user."
fix: "Return false from media_library_infinite_scrolling to keep the Load more button for everyone, and read the user choice with get_user_option( 'infinite_scrolling' )."
aliases: ["media_library_infinite_scrolling", "infinite_scrolling user option", "load more button media library", "wp_enqueue_media infiniteScrolling", "media grid infinite scroll", "disable infinite scrolling media"]
updated: 2026-12-20
---

## Why

The filter `media_library_infinite_scrolling` has existed since 5.8 and defaulted to `false`. WordPress 7.1 flips the default to `true` for the Media Library grid and the media modal. Users with the `upload_files` capability get a profile option, "Disable infinite scrolling in the Media Library grid view". It is stored as the user option `infinite_scrolling` with the string `'true'` or `'false'`, and `'false'` means disabled. `wp_enqueue_media()` reads it to build the default, then applies the filter, so the order is filter, then user choice, then default `true`. A callback on the filter overrides every user, in both directions.

Code that assumed the button, such as scripts that click Load more or tests that count items after the first page, needs a check. Sites that must keep the old behavior, for example for accessibility reasons, return `false` from the filter. Sites that want to force it on return `true`; that also removes the choice of users who opted out.

## Right

```php
<?php
// Keep the Load more button for all users.
add_filter( 'media_library_infinite_scrolling', '__return_false' );

// Read one user's own choice.
$acme_user_disabled = 'false' === get_user_option( 'infinite_scrolling', $user_id );
```

## Test

On 7.1 scroll the grid: more items load without a button. Add the filter above: the Load more button returns for every user, whatever the profile says. Remove it and tick the profile box: only that user sees the button.

## Applies to

Plugins and themes that change the media grid, and agencies that standardize editor settings, on WordPress 7.1 and later.
