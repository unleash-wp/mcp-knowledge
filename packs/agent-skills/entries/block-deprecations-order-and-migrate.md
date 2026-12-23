---
slug: block-deprecations-order-and-migrate
title: "Block deprecations in the wrong order or without migrate"
type: guide
status: released
wordpress:
  min: "5.0"
source: "https://developer.wordpress.org/block-editor/reference-guides/block-api/block-deprecation/"
summary: "List deprecated versions newest first, give each its own attributes, supports and save, and repeat migrate in every entry that needs it, because deprecations are not a chain."
fix: "Order the array newest to oldest and put the migrate step in each deprecation that must apply it."
aliases: ["deprecated order", "migrate", "isEligible", "Block Migration", "rename attribute", "deprecation chain"]
updated: 2026-12-20
---

## Why

If the current `save()` does not match stored markup, the editor tries the entries of `deprecated` from the first to the last and stops at the first whose own `save()` produces valid markup. Only that entry's `migrate` runs, and its result is passed to the current `save()`. Deprecations are not a chain of updates: an entry whose `save()` does not validate is skipped completely, including its `migrate`. A later entry runs after a match only if it defines `isEligible`. Oldest first wastes work on the likely cases. `attributes`, `supports` and `save` are not inherited from the current block, so each entry has to define them. Attribute renames therefore need `migrate` in every old version that still carries the old name.

## Wrong

```js
const v1 = { attributes: oldAttributes, save: saveV1 };
const v2 = { attributes: oldAttributes, save: saveV2, migrate: toContent };

registerBlockType( 'acme/notice', {
	// ...
	deprecated: [ v1, v2 ],
} );
```

## Right

```js
const v1 = { attributes: oldAttributes, save: saveV1, migrate: toContent };
const v2 = { attributes: oldAttributes, save: saveV2, migrate: toContent };

registerBlockType( 'acme/notice', {
	// ...
	deprecated: [ v2, v1 ],
} );
```

## Test

Store a fixture post for each released version. Load each one in the editor and confirm the block opens as valid with the renamed attribute filled. Copy shared helper code into the deprecation file instead of importing it, so later edits cannot change old versions.

## Applies to

Blocks with more than one released markup format. Use `isEligible` when old content is technically valid but still needs new attributes.
