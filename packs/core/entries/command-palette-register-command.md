---
slug: command-palette-register-command
title: "Adding a command to the editor command palette with useCommand"
type: guide
status: released
wordpress:
  min: "6.3"
source: "https://developer.wordpress.org/block-editor/reference-guides/packages/packages-commands/"
summary: "Register a static command with useCommand() inside a component or useCommands() for several, or with registerCommand from the commands store outside React; give it name, label, callback and one of the categories command, view, edit, action."
fix: "Call useCommand() from a component the editor renders, for example through registerPlugin(), with a namespaced name, a translated label and a callback that calls close()."
aliases: ["useCommand", "useCommands", "useCommandLoader", "registerCommand", "command palette", "wp.commands", "cmd+k", "@wordpress/commands", "commands store", "add command to editor"]
updated: 2026-12-20
---

## Why

The command palette opens with Cmd or Ctrl plus K in the editors. A plugin adds an entry with the `@wordpress/commands` package, and the script needs the handle `wp-commands` as a dependency. A static command has a `name` (unique, by convention `plugin/command`), a `label`, a `callback`, and optionally `icon`, `keywords`, `searchLabel`, `context` and `category`. The callback receives an object with `close`; call it, otherwise the palette stays open. Inside React, `useCommand( config )` registers when the component mounts and unregisters when it unmounts, and it always runs the latest callback, so the callback can read current state. `useCommands( [ ... ] )` does the same for a list, and `disabled: true` on a config skips registration. A hook only works inside a component that the editor renders, so mount one from `registerPlugin()` that returns `null`. Outside React, `wp.data.dispatch( wp.commands.store ).registerCommand( config )` and `unregisterCommand( name )` do the same by hand. The `category` is `command` (runs something), `view` (goes to a place), `edit` (opens a document to edit) or `action`; a missing or unknown value becomes `action`, and `workflow` is reserved and cannot be registered. For entries that depend on what the user types, for example a search through pages, use `useCommandLoader` instead of registering many static commands.

## Right

```js
import { registerPlugin } from '@wordpress/plugins';
import { useCommand } from '@wordpress/commands';
import { __ } from '@wordpress/i18n';

function AcmeCommands() {
	useCommand( {
		name: 'acme/open-settings',
		label: __( 'Open Acme settings', 'acme' ),
		category: 'view',
		callback: ( { close } ) => {
			document.location.href = 'admin.php?page=acme';
			close();
		},
	} );
	return null;
}

registerPlugin( 'acme-commands', { render: AcmeCommands } );
```

## Test

Open the post editor, press Cmd or Ctrl plus K and type "Acme": the command appears and, when chosen, closes the palette and opens the settings page. Disable the plugin and the entry is gone.

## Applies to

Plugins that add scripts to the post editor or site editor on WordPress 6.3 and later. The `category` option needs WordPress 7.0 or later; on 6.3 to 6.9 leave it out.
