---
slug: block-api-version-3-iframe-editor
title: "Block registered with apiVersion 2 or lower"
type: change
status: released
wordpress:
  min: "6.3"
source: "https://make.wordpress.org/core/2026/08/03/iframed-editor-changes-in-wordpress-7-1/"
summary: "Register blocks with apiVersion 3: the block.json schema only accepts 3 since WordPress 6.9, and the post editor is moving to always render inside an iframe."
fix: "Set apiVersion to 3 in block.json and test the block inside the iframe editor."
aliases: ["apiVersion 3", "iframe editor", "Block API Version", "apiVersion warning", "block.json apiVersion"]
signals:
  - match: '\bapiVersion\s*:\s*[12]\b'
    class: context
    language: js
    condition: "the value belongs to a block registration and is not inside a deprecated entry that keeps the old version on purpose"
  - match: '[''"]api_version[''"]\s*=>\s*[12]\b'
    class: context
    language: php
    condition: "the array is the argument list of a block registration"
updated: 2026-12-20
---

## Why

A block that stays on apiVersion 2 or lower may break once the post editor always runs in an iframe. WordPress 6.3 started iframing the editor when every registered block used version 3. WordPress 7.0 looks only at the blocks inside the post, while the Gutenberg plugin forces the iframe from 22.6. WordPress 7.1 always uses the iframe, whatever the version. Since 6.9 the block.json schema accepts only 3, and the browser console warns about older versions while `SCRIPT_DEBUG` is on. Raising the number is often the whole change, but the block must then work in a separate document and window.

## Wrong

```json
{
	"$schema": "https://schemas.wp.org/trunk/block.json",
	"apiVersion": 2,
	"name": "acme/notice",
	"title": "Notice"
}
```

## Right

```json
{
	"$schema": "https://schemas.wp.org/trunk/block.json",
	"apiVersion": 3,
	"name": "acme/notice",
	"title": "Notice"
}
```

## Test

Turn `SCRIPT_DEBUG` on and open the editor: the console must show no apiVersion warning for the block. Insert the block, use every control, and check that styles, resizing and event handlers behave as before. The Gutenberg plugin always uses the iframe, so test there too.

## Applies to

Every block registered through block.json or `registerBlockType()`. Core blocks already use version 3.
