---
slug: build-block-with-block-json
title: "How to create a custom block with block.json"
type: guide
status: released
wordpress:
  min: "6.6"
source: "https://developer.wordpress.org/block-editor/getting-started/fundamentals/block-json/"
summary: "Describe the block in block.json, build src/ into build/ with wp-scripts, register the build folder with register_block_type() on init, and register the edit and save functions in JavaScript under the same name."
fix: "Create src/notice/block.json and index.js, run wp-scripts build, and call register_block_type( __DIR__ . '/build/notice' ) on init."
aliases: ["create a block", "custom block", "block.json", "wp-scripts build", "registerBlockType", "static block", "save function"]
updated: 2026-12-20
---

## Why

A static block saves its HTML in the post, so `save()` must return the same markup every time and the editor can read it back. `block.json` is the single source for the name, attributes, supports and asset files. The build tool `@wordpress/scripts` finds each `block.json` under `src/` and writes the compiled block to `build/`, together with an `index.asset.php` file that lists script dependencies and a version. WordPress reads that file when the block registers, so you never list `wp-blocks` or `wp-element` by hand. The attribute reads its value from the saved markup with `source` and `selector`, so the editor can parse the post again. Set `textdomain` and the editor script gets its translations loaded automatically. A current `@wordpress/scripts` lists the `react-jsx-runtime` script, which WordPress has only since 6.6; on 6.3 to 6.5 the editor script does not load, so older sites need an older `@wordpress/scripts`. Use `apiVersion` 3, and spread `useBlockProps()` in `edit` and `useBlockProps.save()` in `save` onto the root element. Register the build folder in PHP with `register_block_type( __DIR__ . '/build/notice' )` on `init`, and call `registerBlockType()` in JavaScript with the name from the same file.

## Right

```js
// src/notice/block.json
// { "$schema": "https://schemas.wp.org/trunk/block.json", "apiVersion": 3, "name": "acme/notice",
//   "title": "Notice", "category": "text", "icon": "info", "textdomain": "acme",
//   "attributes": { "message": { "type": "string", "source": "html", "selector": "p" } },
//   "editorScript": "file:./index.js", "style": "file:./style-index.css" }
// src/notice/index.js. Build with: npx wp-scripts build
import { registerBlockType } from '@wordpress/blocks';
import { RichText, useBlockProps } from '@wordpress/block-editor';
import { __ } from '@wordpress/i18n';
import metadata from './block.json';
import './style.css';

registerBlockType( metadata.name, {
	edit: function Edit( { attributes, setAttributes } ) {
		return (
			<RichText
				{ ...useBlockProps() }
				tagName="p"
				value={ attributes.message }
				onChange={ ( message ) => setAttributes( { message } ) }
				placeholder={ __( 'Write a notice', 'acme' ) }
			/>
		);
	},
	save: ( { attributes } ) => (
		<RichText.Content { ...useBlockProps.save() } tagName="p" value={ attributes.message } />
	),
} );
```

## Test

Run `npx wp-scripts build` and check that `build/notice/block.json`, `index.js` and `index.asset.php` exist. Activate the plugin, insert the block, type a text, save and reload: the text must still be there and the block must not show a recovery message. On the front end the paragraph must carry the class `wp-block-acme-notice`. In the code editor the stored comment must read `wp:acme/notice`.

## Applies to

Plugins and themes with a static block. Change `save()` or the selector of a saved block only together with a deprecation, otherwise existing posts break. Blocks that need data from the server use `render` instead of `save`, see the dynamic block guide.
