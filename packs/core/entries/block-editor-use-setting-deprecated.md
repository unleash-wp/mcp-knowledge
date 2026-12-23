---
slug: block-editor-use-setting-deprecated
title: "Block editor code that calls useSetting()"
type: change
status: released
wordpress:
  min: "6.5"
source: "https://developer.wordpress.org/block-editor/reference-guides/packages/packages-block-editor/"
summary: "useSetting() from @wordpress/block-editor is deprecated since WordPress 6.5 and logs a warning; useSettings() reads several settings in one call."
fix: "Import useSettings and pass all setting paths in one call; it returns an array in the same order."
aliases: ["useSetting", "useSettings", "wp.blockEditor.useSetting", "useSetting deprecated", "read block setting", "theme.json setting in editor"]
signals:
  - match: '\buseSetting\s*\('
    class: context
    language: js
    condition: "the call is the hook from @wordpress/block-editor, not a function of the same name in the project"
updated: 2026-12-20
---

## Why

`useSetting( path )` reads one theme.json setting for the current block. Since WordPress 6.5 it is deprecated: the editor logs a deprecation warning and forwards the call to `useSettings()`. The code does not break, but the warning stays in the console and hides real problems. `useSettings()` takes any number of paths and returns the values as an array in the same order, with one lookup instead of one per setting.

## Wrong

```js
import { useSetting } from '@wordpress/block-editor';

export default function Edit() {
	const fontSizes = useSetting( 'typography.fontSizes' );
	const hasDropCap = useSetting( 'typography.dropCap' );
	return null;
}
```

## Right

```js
import { useSettings } from '@wordpress/block-editor';

export default function Edit() {
	const [ fontSizes, hasDropCap ] = useSettings( 'typography.fontSizes', 'typography.dropCap' );
	return null;
}
```

## Test

Open the editor with the browser console visible and insert the block. The console must show no warning that names `wp.blockEditor.useSetting`. Check that each value still lands in the right variable, because the order of the array follows the order of the paths.

## Applies to

Edit components and editor hooks of blocks and plugins that run in WordPress 6.5 or later. Plugins that still support older versions need a fallback, since `useSettings` does not exist there.
