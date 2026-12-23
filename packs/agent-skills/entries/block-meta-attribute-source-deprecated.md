---
slug: block-meta-attribute-source-deprecated
title: "Block attribute with the meta source"
type: change
status: released
wordpress:
  min: "5.0"
source: "https://developer.wordpress.org/block-editor/reference-guides/block-api/block-attributes/"
summary: "The meta attribute source is deprecated; read and write post meta with useEntityProp and register the meta field for the REST API."
fix: "Register the meta with show_in_rest and use useEntityProp in the edit component."
aliases: ["meta source", "block attribute meta", "useEntityProp", "post meta block", "Meta Box Block", "show_in_rest"]
updated: 2026-12-20
---

## Why

Attributes with `source: 'meta'` tie a block to post meta through an older mechanism that the documentation marks as deprecated. The value lives in post meta, not in the saved block content. The supported route is the entity hooks: `useEntityProp()` returns the meta object of the current post and a setter. The field must be registered with `show_in_rest` set to true, because the editor loads and saves meta through the REST API. Without that the value never arrives and the input stays empty.

## Wrong

```js
registerBlockType( 'acme/byline', {
	attributes: {
		author: {
			type: 'string',
			source: 'meta',
			meta: 'author',
		},
	},
} );
```

## Right

```js
import { useSelect } from '@wordpress/data';
import { useEntityProp } from '@wordpress/core-data';

function Edit() {
	const postType = useSelect( ( select ) => select( 'core/editor' ).getCurrentPostType(), [] );
	const [ meta, setMeta ] = useEntityProp( 'postType', postType, 'meta' );
	return (
		<input
			value={ meta.author || '' }
			onChange={ ( event ) => setMeta( { ...meta, author: event.target.value } ) }
		/>
	);
}
```

## Test

Register the field with `register_post_meta()`, `show_in_rest`, `single` and `type`, otherwise the value is an array and a string. Set a value in the editor, save, reload and check the database row. Confirm that an empty value saves as empty.

## Applies to

Blocks that edit post meta. Register the meta for the post type in PHP on `init`.
