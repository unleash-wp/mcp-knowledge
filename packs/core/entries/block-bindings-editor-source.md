---
slug: block-bindings-editor-source
title: "Editor side of a block bindings source with registerBlockBindingsSource()"
type: guide
status: released
wordpress:
  min: "6.7"
source: "https://developer.wordpress.org/block-editor/reference-guides/packages/packages-blocks/"
summary: "A PHP source only renders on the front end; the editor needs registerBlockBindingsSource() with getValues, and setValues plus canUserEditValue if the user may change the value; without canUserEditValue the bound field stays read-only."
fix: "Register the same name in JavaScript with getValues returning an object of attribute values, add setValues and canUserEditValue to allow editing, and keep label and usesContext in PHP."
aliases: ["registerBlockBindingsSource", "getValues", "setValues", "canUserEditValue", "getFieldsList", "block bindings editor", "bound attribute read only", "unregisterBlockBindingsSource", "block bindings javascript", "custom binding source editor"]
updated: 2026-12-20
---

## Why

`register_block_bindings_source()` in PHP decides what visitors see. The block editor does not call PHP callbacks, so for the editor you register the same name again in JavaScript with `registerBlockBindingsSource()` from `@wordpress/blocks` (6.7). `label` and `usesContext` may come from PHP; any other property, such as `getValues`, belongs to the client, and registering client properties twice only logs "already registered". The name needs a namespace and lowercase letters, digits and hyphens, as `my-plugin/source`; a wrong name or a property that is not a function logs a warning and nothing is registered. The editor calls `getValues( { select, context, clientId, bindings } )` once per source with all bound attributes of the block, where `bindings` maps each attribute to `{ args }`, and expects an object `{ attributeName: value }`. A source without `getValues` shows its label instead of a value. To let the user type into the bound field, add `setValues( { select, dispatch, context, clientId, bindings } )`, where each binding has `args` and the new value in `newValue`, and `canUserEditValue( { select, context, args } )`, which returns true when editing is allowed. The editor treats a missing `canUserEditValue` like false, so the field is disabled; this is why a source with `setValues` still looks read-only. `context` only holds keys that the PHP registration lists in `uses_context`; the editor cannot add them from JavaScript. Read data with `select`, such as `select( coreStore )`, and add the context keys you read to `uses_context` in PHP so they arrive in `context`.

## Right

```js
import { registerBlockBindingsSource } from '@wordpress/blocks';
import { store as coreStore } from '@wordpress/core-data';

registerBlockBindingsSource( {
	name: 'acme/subtitle',
	getValues( { select, context, bindings } ) {
		const record = select( coreStore ).getEditedEntityRecord( 'postType', context.postType, context.postId );
		const values = {};
		for ( const attribute of Object.keys( bindings ) ) {
			values[ attribute ] = record?.meta?.acme_subtitle ?? '';
		}
		return values;
	},
	setValues( { dispatch, context, bindings } ) {
		const [ binding ] = Object.values( bindings );
		dispatch( coreStore ).editEntityRecord( 'postType', context.postType, context.postId, {
			meta: { acme_subtitle: binding.newValue },
		} );
	},
	canUserEditValue: () => true,
} );
```

## Test

In the editor insert a paragraph bound to `acme/subtitle`. It shows the meta value; type in it, save the post and reload: the meta holds the new text. Remove `canUserEditValue` and the paragraph is no longer editable.

## Applies to

Plugins that add binding sources on WordPress 6.7 and later. The meta key must be registered with `show_in_rest` for the editor to read and save it, and the PHP source needs `uses_context` with `postId` and `postType` if you read them from `context`.
