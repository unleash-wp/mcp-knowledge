---
slug: block-attribute-role-content
title: "Block attributes need role content to stay editable in content only mode"
type: guide
status: released
wordpress:
  min: "6.7"
source: "https://developer.wordpress.org/block-editor/reference-guides/block-api/block-attributes/"
summary: "Marking an attribute with role content in block.json says it is user-editable content, which content only locking relies on; role local keeps an attribute out of the saved markup; before 6.7 the property was __experimentalRole."
fix: "Add \"role\": \"content\" to each attribute the user may change, \"role\": \"local\" to temporary ones, and use __experimentalRole only for 6.6 and earlier."
aliases: ["role content", "__experimentalRole", "contentOnly", "templateLock contentOnly", "content only editing", "role local", "attribute role", "block locking content", "content only block"]
updated: 2026-12-20
---

## Why

With `templateLock: contentOnly`, or the content only mode that patterns and sections use, the editor hides structure controls and lets people change content only. What counts as content comes from the block's attributes. In `block.json`, `role` tells the editor what kind of value an attribute holds. The value `content` says that a person writes or picks it, and this is why such a block can still be edited where everything around it is locked to content only. The value `local` is meant for temporary data: the serializer skips it, so it never ends up in the post. A custom block whose attributes carry no role gives the editor no sign of what is content, so mark them yourself. The property was `__experimentalRole` before 6.7; the editor reads both names, so a block that must work on older versions can set both. Mark the text, media and link attributes a visitor sees as `content`, and leave settings such as a style choice, a layout key or an ID without it. Use `local` only for state that must not reach the markup, since a local attribute is lost on save.

## Right

```json
{
	"apiVersion": 3,
	"name": "acme/card",
	"title": "Card",
	"category": "design",
	"attributes": {
		"title": { "type": "string", "source": "html", "selector": "h3", "role": "content" },
		"imageId": { "type": "number", "role": "content" },
		"style": { "type": "string", "default": "plain" },
		"isOpen": { "type": "boolean", "role": "local" }
	}
}
```

## Test

Insert the block into a pattern, lock the pattern group with `templateLock` set to `contentOnly` and select the card: the title and image can be changed. Save and check that `isOpen` is not in the saved markup.

## Applies to

Block authors on WordPress 6.7 and later; use `__experimentalRole` for 6.6 and earlier. The lock itself is set on the container (`templateLock`) or by the pattern, not in the attribute.
