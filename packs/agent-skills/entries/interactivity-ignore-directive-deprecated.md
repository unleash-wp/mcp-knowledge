---
slug: interactivity-ignore-directive-deprecated
title: "data-wp-ignore used to exclude a region"
type: change
status: released
wordpress:
  min: "6.9"
source: "https://make.wordpress.org/core/2026/11/17/changes-to-the-interactivity-api-in-wordpress-7-2/"
summary: "data-wp-ignore was deprecated in WordPress 6.9 and is removed in 7.2; the element is now hydrated like any other, so its directives run."
fix: "Scope data-wp-interactive to the elements that need it and do not wrap other parts with data-wp-ignore."
aliases: ["data-wp-ignore", "prevent hydration", "Interactivity deprecated", "exclude region", "router region error", "context inheritance"]
updated: 2026-12-20
---

## Why

The directive was meant to keep a part of an interactive region from hydrating. In practice it broke context inheritance and caused problems with client-side navigation in the interactivity router, without solving a real need. WordPress 6.9 deprecated it. WordPress 7.2 removed it: an element that carries the attribute is hydrated like any other element and logs a warning in development mode. Markup that relied on skipping hydration now runs its directives. Restructure: give the interactive part its own root with `data-wp-interactive` and keep static parts outside that root.

## Wrong

```html
<div data-wp-interactive="acme">
	<button data-wp-on--click="actions.toggle">Toggle</button>
	<div data-wp-ignore>
		<p>Static content that other scripts manage.</p>
	</div>
</div>
```

## Right

```html
<div data-wp-interactive="acme">
	<button data-wp-on--click="actions.toggle">Toggle</button>
</div>
<div>
	<p>Static content that other scripts manage.</p>
</div>
```

## Test

Search the markup and templates for the attribute. On 7.2 the console warns about it with `SCRIPT_DEBUG` on; remove it. After the change, run a client-side navigation between two pages that contain the block and confirm that context values reach the nested elements.

## Applies to

WordPress 6.9 and later. On 6.9 to 7.1 the attribute is deprecated, from 7.2 it has no effect.
