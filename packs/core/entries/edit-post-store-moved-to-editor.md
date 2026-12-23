---
slug: edit-post-store-moved-to-editor
title: "Editor state read or changed through the core/edit-post store"
type: change
status: released
wordpress:
  min: "6.5"
source: "https://developer.wordpress.org/block-editor/reference-guides/packages/packages-edit-post/"
summary: "Selectors and actions for panels, the inserter, the list view, the publish sidebar and the editor mode moved from core/edit-post to core/editor; the old ones warn and forward."
fix: "Call the same name on select( 'core/editor' ) or dispatch( 'core/editor' )."
aliases: ["core/edit-post", "isEditorPanelOpened", "toggleEditorPanelOpened", "isInserterOpened", "switchEditorMode", "toggleDistractionFree", "edit-post store deprecated", "open editor panel"]
signals:
  - match: '[''"]core/edit-post[''"]\s*\)\s*\.\s*(?:isEditorPanel(?:Removed|Enabled|Opened)|toggleEditorPanel(?:Enabled|Opened)|removeEditorPanel|isPublishSidebarOpened|(?:open|close|toggle)PublishSidebar|isInserterOpened|setIsInserterOpened|isListViewOpened|setIsListViewOpened|switchEditorMode|toggleDistractionFree)\b'
    class: context
    language: js
    condition: "the call reads or changes editor state; the same name on core/editor is the replacement"
updated: 2026-12-20
---

## Why

Editor state that both the post editor and the site editor need moved to the `core/editor` store: whether a panel is open, enabled or removed, the inserter and the list view, the publish sidebar, the editor mode and distraction free mode. Panel state changed in 6.5, the publish sidebar, editor mode and distraction free mode in 6.6. The old selectors and actions in `core/edit-post` still run, log a deprecation warning and call the new store, so nothing breaks yet. The name stays the same, only the store changes. Preferences such as `isFeatureActive` are not part of this move.

## Wrong

```js
import { select, dispatch } from '@wordpress/data';

const open = select( 'core/edit-post' ).isEditorPanelOpened( 'acme/panel' );
if ( ! open ) {
	dispatch( 'core/edit-post' ).toggleEditorPanelOpened( 'acme/panel' );
}
```

## Right

```js
import { select, dispatch } from '@wordpress/data';

const open = select( 'core/editor' ).isEditorPanelOpened( 'acme/panel' );
if ( ! open ) {
	dispatch( 'core/editor' ).toggleEditorPanelOpened( 'acme/panel' );
}
```

## Test

Run the code in the post editor with the console visible. The console must show no warning that names `select( 'core/edit-post' )` or `dispatch( 'core/edit-post' )`, and the panel must still open and close.

## Applies to

Editor scripts that control panels, the inserter, the list view or the publish sidebar from code. `core/editor` is available in the post editor and the site editor.
