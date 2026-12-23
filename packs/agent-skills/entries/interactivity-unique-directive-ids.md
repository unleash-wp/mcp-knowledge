---
slug: interactivity-unique-directive-ids
title: "Several handlers of one type on an element with wrong ids"
type: change
status: released
wordpress:
  min: "6.9"
source: "https://make.wordpress.org/core/2026/11/17/changes-to-the-interactivity-api-in-wordpress-7-2/"
summary: "To attach more than one directive of the same type to one element, append a unique id after three hyphens, as in data-wp-on--click---plugin-a."
fix: "Use the triple dash id suffix and put the id at the end of the attribute name."
aliases: ["unique id", "data-wp-on click ---", "multiple directives", "data-wp-watch id", "plugin conflict Interactivity", "triple dash"]
updated: 2026-12-20
---

## Why

HTML does not allow two attributes with the same name on one element, yet two plugins may both want a click handler on a shared button. WordPress 6.9 added a standard way: write `---` after the directive and then an id. The triple dash separates the id from the event suffix, so `click` stays the event name and `plugin-a` is the id. The id must be last, and it only has to differ from the other ids of the same directive on that element. Until WordPress 7.1 the two hyphen form was accepted with a deprecation warning. Since 7.2 `data-wp-on--click--plugin-a` listens for an event named `click--plugin-a`, and `data-wp-watch`, `data-wp-init` and `data-wp-run` skip a directive that has a suffix. Both fail silently in production.

## Wrong

```html
<button
	data-wp-on--click--plugin-a="plugin-a::actions.track"
	data-wp-on--click--plugin-b="plugin-b::actions.track"
>
	Buy
</button>
```

## Right

```html
<button
	data-wp-on--click---plugin-a="plugin-a::actions.track"
	data-wp-on--click---plugin-b="plugin-b::actions.track"
>
	Buy
</button>
```

## Test

Click the button and confirm that both actions run. Check that the console shows no warning about directive names.

## Applies to

WordPress 6.9 and later. The same id syntax works for `data-wp-watch`, `data-wp-init` and `data-wp-run`.
