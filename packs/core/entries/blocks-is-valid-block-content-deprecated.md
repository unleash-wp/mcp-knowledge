---
slug: blocks-is-valid-block-content-deprecated
title: "Block validation with isValidBlockContent()"
type: change
status: released
wordpress:
  min: "6.0"
source: "https://developer.wordpress.org/block-editor/reference-guides/packages/packages-blocks/"
summary: "isValidBlockContent() from @wordpress/blocks is deprecated since Gutenberg 12.6; validateBlock() takes the whole block object and also returns the validation issues."
fix: "Pass the full block object to validateBlock() and read the first item of the array it returns."
aliases: ["isValidBlockContent", "validateBlock", "validate block", "invalid block", "block validation", "wp.blocks.isValidBlockContent"]
signals:
  - match: '\bisValidBlockContent\s*\('
    class: context
    language: js
    condition: "the call is the function from @wordpress/blocks, not a function of the same name in the project"
updated: 2026-12-20
---

## Why

`isValidBlockContent( blockType, attributes, originalContent )` builds a block object from three loose arguments and passes it to `validateBlock()`. It is deprecated since Gutenberg 12.6, logs a deprecation warning that says it "introduces opportunity for data loss", and names `validateBlock` as the alternative. `validateBlock( block )` takes the block object as the parser produced it and returns an array: the first item is the verdict, the second lists the validation issues, which the old function throws away.

## Wrong

```js
import { isValidBlockContent } from '@wordpress/blocks';

export function isSavedBlockValid( block ) {
	return isValidBlockContent( block.name, block.attributes, block.originalContent );
}
```

## Right

```js
import { validateBlock } from '@wordpress/blocks';

export function isSavedBlockValid( block ) {
	const [ isValid ] = validateBlock( block );
	return isValid;
}
```

## Test

Run the check on a block whose saved markup was edited by hand. It must be reported as invalid, and the second item of the result must list the issues. The console must show no deprecation warning for `isValidBlockContent`.

## Applies to

Editor code, migration tools and tests that validate parsed blocks with `@wordpress/blocks`.
