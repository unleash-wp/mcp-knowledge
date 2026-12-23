---
slug: jquery-ui-1-14-2-update
title: "jQuery UI 1.14.2 in WordPress 7.1: removed helpers and uiBackCompat"
type: change
status: released
topic: plugin-basics
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/07/29/jquery-ui-updated-to-1-14-2-in-wordpress-7-1/"
summary: "WordPress 7.1 bundles jQuery UI 1.14.2 instead of 1.13.3, sets jQuery.uiBackCompat to true, and the helpers $.fn._form, $.ui.ie, $.ui.safeActiveElement and $.ui.safeBlur no longer exist."
fix: "Remove calls to the dropped helpers, use document.activeElement and plain blur(), and test widgets and sortables of your admin screens on 7.1."
aliases: ["jquery-ui-core 1.14", "jQuery.uiBackCompat", "$.ui.safeActiveElement", "$.ui.safeBlur", "$.ui.ie", "$.fn._form", "jquery-ui-sortable", "jquery-ui-dialog", "jquery ui internet explorer"]
updated: 2026-12-20
---

## Why

The jQuery UI handles that WordPress registers, such as `jquery-ui-core`, `jquery-ui-sortable` and `jquery-ui-dialog`, now load version 1.14.2. Support for Internet Explorer and legacy Edge is gone, in line with the browser support policy. WordPress runs `jQuery.uiBackCompat = true` before the core script, so code written against the older API keeps working. Four helpers were deleted: `$.fn._form`, `$.ui.ie`, `$.ui.safeActiveElement` and `$.ui.safeBlur`. A plugin that calls one of them fails with a TypeError when the script runs, usually when a dialog or sortable is created.

Replace them with the platform: `document.activeElement` and the element's own `blur()`, and feature checks instead of `$.ui.ie`. Do not ship your own copy of jQuery UI over the core handle; depend on the registered handles.

## Wrong

```js
const active = jQuery.ui.safeActiveElement( document );
jQuery.ui.safeBlur( active );
```

## Right

```js
const active = document.activeElement;
if ( active && active !== document.body ) {
	active.blur();
}
```

## Test

Load an admin screen of the plugin on 7.1 with the browser console open. The wrong code throws `jQuery.ui.safeActiveElement is not a function`; the right code runs without errors. Open a dialog and drag a sortable item to check that nothing else broke.

## Applies to

Plugins and themes with jQuery UI code on WordPress 7.1 and later.
