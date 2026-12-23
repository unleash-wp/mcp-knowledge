---
slug: interactivity-no-actions-in-bind
title: "Store action used to compute an attribute value"
type: change
status: released
wordpress:
  min: "6.8"
source: "https://make.wordpress.org/core/2026/11/17/changes-to-the-interactivity-api-in-wordpress-7-2/"
summary: "Directives that set values, such as data-wp-bind, must read state, context or derived state, not call actions; since WordPress 7.2 a negated function is no longer called and the value is undefined."
fix: "Move the logic into a getter under state and reference state.name in the directive."
aliases: ["data-wp-bind actions", "derived state getter", "actions.isOpen", "Interactivity warning", "! Operator Directive", "state instead of actions"]
updated: 2026-12-20
---

## Why

Actions are meant to react to events. Using them to decide what an attribute, class or text shows has always been an anti-pattern. WordPress 6.8 to 7.1 call the function and log a deprecation warning. Since WordPress 7.2 the function is not called at all: the value resolves to `undefined`, so `data-wp-bind--hidden="!actions.isOpen"` silently stops working, with a warning only when `SCRIPT_DEBUG` is on. A getter under `state` can read the context and return the value, and the server can compute the same value, so the first HTML is right too. Define `get isOpen()` under `state` and read `getContext()` inside it.

## Wrong

```html
<div
	data-wp-interactive="acme"
	data-wp-bind--hidden="!actions.isOpen"
>
	Content
</div>
```

## Right

```html
<div
	data-wp-interactive="acme"
	data-wp-bind--hidden="!state.isOpen"
>
	Content
</div>
```

## Test

Load the page with the console open and `SCRIPT_DEBUG` on: no warning about store functions in directives may appear. On 7.2 the element must toggle with the context value; with the Wrong code it never changes. Set the initial value in PHP as well.

## Applies to

All directives that bind values: `data-wp-bind`, `data-wp-class`, `data-wp-style`, `data-wp-text`. Only the `on`, `init` and `watch` groups should call actions or callbacks.
