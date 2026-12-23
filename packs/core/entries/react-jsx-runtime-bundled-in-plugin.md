---
slug: react-jsx-runtime-bundled-in-plugin
title: "Bundling react/jsx-runtime in a plugin script: use the react-jsx-runtime handle from WordPress"
type: ai-mistake
status: released
topic: extend-the-editor
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/07/24/react-19-punted-beyond-wordpress-7-1-experiment-in-gutenberg/"
summary: "A custom bundler setup that includes react/jsx-runtime in the plugin file runs a second copy of the JSX runtime next to the one WordPress provides, which breaks when core moves to React 19; WordPress 7.1 and 7.2 still ship React 18.3.1."
fix: "Keep react and react/jsx-runtime external, depend on the script handles react and react-jsx-runtime, or build with @wordpress/scripts which does it for you."
aliases: ["react-jsx-runtime", "ReactJSXRuntime", "react/jsx-runtime bundled", "react 19 wordpress", "string refs react 19", "defaultProps function components", "externals react wordpress webpack", "wp-scripts dependency extraction", "vite react wordpress plugin"]
updated: 2026-12-20
---

## Why

WordPress 7.1 stays on React 18.3. A trial upgrade to React 19 in Gutenberg was reverted because plugins broke, and it continues as an experiment in the Gutenberg plugin; 7.2 still ships 18.3.1. The main cause of the breakage was a plugin that bundles its own `react/jsx-runtime`. Elements made by the bundled runtime are handed to the React that WordPress provides. This works while both are version 18 and fails when core changes, because the element format is different. Vite, esbuild and hand-made webpack setups with the automatic JSX transform do this by default. `@wordpress/scripts` does not: it maps `react/jsx-runtime` to the global `ReactJSXRuntime` and adds the `react-jsx-runtime` handle to the generated `.asset.php` dependencies.

The second source of trouble is code that React 19 removed after long deprecation: string refs, `defaultProps` on function components and the legacy context API. Core adds a compatibility layer for some of them, but the fix is to remove them. Test the plugin with the Gutenberg React 19 experiment on and look for console errors in blocks, sidebar plugins and admin pages.

## Wrong

```js
// vite.config.js: the JSX runtime ends up inside the plugin file.
export default {
	build: {
		rollupOptions: { external: [ 'react', 'react-dom' ] },
	},
};
```

## Right

```js
// vite.config.js: all React entry points stay external and map to WordPress globals.
export default {
	build: {
		rollupOptions: {
			external: [ 'react', 'react-dom', 'react/jsx-runtime' ],
			output: { globals: { react: 'React', 'react-dom': 'ReactDOM', 'react/jsx-runtime': 'ReactJSXRuntime' } },
		},
	},
};
```

## Test

Open the built file and search for `jsx-runtime` or `jsxs`: the wrong build contains the runtime code, the right build does not. Make sure the script is enqueued with `react-jsx-runtime` in its dependencies, or the global is undefined.

## Applies to

Plugins with their own JavaScript build on WordPress 7.1 and later, where the handle `react-jsx-runtime` exists. Check older versions before relying on the handle.
