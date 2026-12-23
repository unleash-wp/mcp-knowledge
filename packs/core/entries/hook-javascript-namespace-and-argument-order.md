---
slug: hook-javascript-namespace-and-argument-order
title: "JavaScript hooks (@wordpress/hooks): the namespace is required and the argument order differs from PHP"
type: guide
status: released
wordpress:
  min: "5.0"
source: "https://developer.wordpress.org/block-editor/reference-guides/packages/packages-hooks/"
summary: "addFilter( hookName, namespace, callback, priority ) takes a namespace as the second argument and no accepted-args count; removeAction needs the same namespace."
fix: "Give each callback a namespace of your own, add it with wp.hooks.addFilter or addAction, and remove it with the same hook name and namespace."
aliases: ["wp.hooks addFilter", "@wordpress/hooks", "addAction javascript wordpress", "removeFilter namespace", "js filter hook gutenberg", "wp.hooks.applyFilters", "javascript hooks namespace"]
updated: 2026-12-20
---

## Why

The `@wordpress/hooks` package (global `wp.hooks`) brings actions and filters to JavaScript, and block editor filters such as `blocks.registerBlockType` use it. Its signature is `addFilter( hookName, namespace, callback, priority = 10 )`. The namespace is a string like `my-plugin/feature` that identifies your callback, it is required, and it is what you pass to `removeFilter( hookName, namespace )`. There is no `accepted_args`: the callback gets all arguments. Priority works as in PHP, lower first. A hook name may contain letters, numbers, dashes, periods and underscores; an invalid name is reported with `console.error` and the callback is not added. The result of `applyFilters()` is what the last callback returns, so a filter callback must return the value, as in PHP.

## Wrong

```js
// PHP-style call: no namespace, the callback is taken as the namespace and the call is rejected.
wp.hooks.addFilter( 'editor.title', ( title ) => title + '?', 10 );
```

## Right

```js
wp.hooks.addFilter( 'editor.title', 'acme/title', ( title ) => title + '!' );
wp.hooks.removeFilter( 'editor.title', 'acme/title' );
```

## Test

Run `wp.hooks.applyFilters( 'editor.title', 'Hi' )` in the console after adding. In a Node check with the package (version 5.3.0), two filters with priority 5 and 10 ran in that order, and removing with a namespace that was never added returned 0.

## Applies to

Editor scripts, front end scripts and admin scripts that depend on `wp-hooks`; the package is included in the block editor bundle.
